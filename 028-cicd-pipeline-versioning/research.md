# Phase 0 Research: CI/CD Pipeline & Automatic Versioning

## 1. The version number is Jenkins' own build number, applied only at build time — never committed

**Decision**: Each pipeline run's version is `<base>-<BUILD_NUMBER>` (e.g., `0.0.1-42`), where
`BUILD_NUMBER` is Jenkins' own per-job counter (guaranteed strictly increasing, never reused, even
across a failed run — spec.md FR-003). This value is passed into the Gradle build and the npm build
as a command-line argument at build time; neither `build.gradle` nor `package.json` is ever edited
by a commit the pipeline makes.

**Rationale**: Jenkins' `BUILD_NUMBER` already satisfies FR-003's "strictly greater, no duplicates"
requirement natively — no custom counter file, database row, or git tag is needed to invent that
guarantee ourselves. Not committing the version back to git avoids the classic CI self-trigger
problem (a bot commit bumping the version would itself be a push to `main`, which would trigger the
pipeline again) and the extra complexity of granting the Jenkins job git push credentials and a
`[skip ci]`-style guard just to avoid that loop. FR-005 ("discoverable from that run's own output or
resulting artifacts") is satisfied without persistence: the version is in the Jenkins build's own
console output, in the Docker image tag, and in the archived frontend build's filename.

**Alternatives considered**: A custom monotonic counter (a file or database row incremented by the
pipeline) — rejected, reinvents a guarantee Jenkins already provides for free. Committing the bumped
version back to `build.gradle`/`package.json` on every run — rejected for the self-trigger-loop
reason above; also conflicts with this project's Constitution requiring all changes to go through a
pull request (a bot committing directly to `main` would bypass that). Semantic-versioning inference
(deciding major/minor/patch from commit contents) — rejected, spec.md's own Assumptions already rule
this out as unrequested scope.

## 2. `build.gradle` needs one small, explicit change to accept an externally-supplied version

**Finding**: Gradle's command-line `-Pfoo=bar` sets a project property before the build script
runs, but `appointment-scheduler-backend/build.gradle` doesn't currently read any such
property for `version` — so passing a version on the command line today would have no effect; the
build's version stays whatever the script hardcodes.

**Decision**: Change `build.gradle`'s version line to:

```groovy
version = project.hasProperty('appVersion') ? project.appVersion : '0.0.1-SNAPSHOT'
```

Deliberately named `appVersion`, not `version`, to sidestep any ambiguity with Gradle's own reserved
handling of a bare `-Pversion=` — this way there's exactly one clear source: `-PappVersion=X` from
the pipeline, or the existing placeholder for every local/non-CI build.

**Rationale**: This is the smallest possible change that makes FR-001/FR-004 actually true — without
it, the `Jenkinsfile` could pass `-PappVersion=0.0.1-42` all day and the built jar/Docker image would
still be stamped `0.0.1-SNAPSHOT`. It's also independently useful: `./gradlew build -PappVersion=1.2.3`
now works for a manual, ad hoc versioned build outside the pipeline too.

**Alternatives considered**: A Gradle versioning plugin (e.g., one that derives a version from git
describe/tags) — rejected as unneeded complexity for a scheme this simple (Constitution Principle
VI); the plain property check above is one line and needs no new dependency.

## 3. The frontend needs no code change — `npm version` handles it entirely at build time

**Decision**: The `Jenkinsfile`'s frontend stage runs
`npm version "$APP_VERSION" --no-git-tag-version --allow-same-version` immediately before
`npm run build` — this rewrites `package.json`'s `version` field in the (ephemeral, per-build)
Jenkins workspace only, never committed, then the build picks it up the same way a manually-bumped
version would.

**Rationale**: `npm version` already does exactly what's needed out of the box (`--no-git-tag-version`
stops it from also trying to commit/tag, which the workspace's git state may not even support
cleanly in a CI checkout) — no equivalent one-line `build.gradle`-style change is needed on the
frontend side at all.

**Alternatives considered**: None seriously — this is npm's own built-in, standard mechanism for
exactly this situation.

## 4. Cross-feature dependency: the backend `Dockerfile`

**Finding**: `027-environment-setup-guide`'s own research.md (#2) already decided a
`appointment-scheduler-backend/Dockerfile` needs to exist (a two-stage Gradle→JRE build) —
for that feature's Test/Prod setup-guide section, not for this one. As of this plan, `027` has been
planned and tasked but not yet implemented, so that file doesn't exist in the repository yet.

**Decision**: This feature's own tasks check whether the `Dockerfile` already exists (i.e., whether
`027` was implemented first) before writing one. If it's still missing when `028` is implemented,
`028` creates it — using the exact shape `027`'s research.md #2 already specified, so there's no
divergent second design for the same file regardless of implementation order. Whichever feature
implements it first is the one that actually creates it; the other simply reuses it.

**Rationale**: Two independently-planned features legitimately need the same small artifact
(Constitution Principle VI's proportionality doesn't call for inventing a third, shared
"infrastructure" feature just to own one Dockerfile) — citing the earlier decision and reusing it
verbatim, whichever order the two features actually land in, keeps a single source of truth rather
than two competing Dockerfiles.

## 5. Three separate repos, not one monorepo — where the `Jenkinsfile` lives and how it's triggered

**Finding**: `appointment-scheduler-specs`, `appointment-scheduler-backend`, and
`appointment-scheduler-web-ui` are three independent git repositories (confirmed by inspecting the
actual working-copy layout under `D:\development` — the `appointment-scheduler-specs` and
`modules/appointment-scheduler-*` paths seen from `project-governance` are symlinks into three
separate sibling repos, each with its own `.git`). There is no single "repository root" that spans
all three, so this plan's earlier "`Jenkinsfile` at the repository root" was underspecified — it
needs one specific repo to live in, and the pipeline needs to explicitly check out the *other* two
as part of its own steps rather than assuming they're already present in one working copy.

**Decision**: The `Jenkinsfile` lives at the root of the `appointment-scheduler-specs` repo — per
this project's own placement rule (project-specific content belongs there; only genuinely
project-agnostic material belongs in `project-governance`), and because that repo is the natural
neutral orchestrator: it's not "owned" by either the backend or the frontend the way putting the
Jenkinsfile inside one of those two repos would be. One Jenkins Pipeline job ("Pipeline script from
SCM," SCM = `appointment-scheduler-specs`, script path = `Jenkinsfile`), built against `main` only
(not a Multibranch Pipeline — see below). Its own stages explicitly check out
`appointment-scheduler-backend` and `appointment-scheduler-web-ui` (each pinned to their own `main`)
into subdirectories of the same workspace before building each. **Two GitHub webhooks — one on
`appointment-scheduler-backend`, one on `appointment-scheduler-web-ui` — both point at this same
Jenkins job**, so a push to *either* repo triggers one run that rebuilds and re-versions *both*
under one new shared `BUILD_NUMBER` (satisfying FR-002's "always carry the identical version, never
two different numbers for the same push" even though the two apps live in separate repos and are
pushed to independently). `appointment-scheduler-specs` itself does not need a webhook — pushes to
it (new specs) don't trigger a build.

**Rationale**: Rebuilding both apps on a push to either one is simpler and more robust than trying
to keep two independently-triggered jobs' build-number sequences in lockstep with each other
(Principle VI) — the alternative (detect which repo changed, coordinate a shared counter across two
jobs) is meaningfully more complex for a guarantee ("always the same version") that a single shared
job trivially provides for free. The Multibranch Pipeline question is unaffected by this finding:
version-bumping is still scoped to `main` only (spec.md Assumptions), so a single job pointed at
`main` remains simpler than auto-discovering every branch across three repos.

**Correction found while writing the `Jenkinsfile` (T004)**: The plain Jenkins GitHub plugin's
webhook trigger ("GitHub hook trigger for GITScm polling") only fires a job when the incoming
webhook's repository matches that *job's own configured SCM URL* — since this job's SCM is
`appointment-scheduler-specs`, a webhook from `appointment-scheduler-backend` or
`appointment-scheduler-web-ui` would never match it, so the design above (as stated) wouldn't
actually trigger. **Fix**: use the **Generic Webhook Trigger** plugin instead, via a `triggers`
block in the `Jenkinsfile` itself — its webhook URL
(`/generic-webhook-trigger/invoke?token=<shared-token>`) isn't tied to any job's SCM at all, so the
identical URL can be registered as both repos' webhook, and a regex filter on the payload's `ref`
field (`refs/heads/main`) keeps the main-only scoping (spec.md Assumptions). This changes research.md
#6's plugin list (Generic Webhook Trigger, not the GitHub plugin, is what actually triggers the
job) but changes nothing else about this decision's Rationale or Alternatives below — kept visible
here per Principle I rather than silently rewriting #6.

**Alternatives considered**: Putting the `Jenkinsfile` inside `appointment-scheduler-backend` or
`appointment-scheduler-web-ui` instead — rejected, arbitrarily privileges one app's repo as the
pipeline's home when the pipeline is about both equally. Two separate Jenkins jobs (one per app),
each with its own version counter, reconciled after the fact — rejected per the Rationale above:
strictly more moving parts for a guarantee this feature needs to hold exactly, not approximately.
Polling SCM on a schedule instead of a webhook — rejected, adds latency and load for no benefit over
a webhook, which GitHub already supports natively and FR-007 explicitly asks for ("triggers...
automatically", not "eventually notices"). A Multibranch Pipeline — rejected per the Rationale
above; can be revisited if per-branch CI becomes a real future need, which isn't what's being asked
for here.

## 6. Jenkins-on-EC2 setup shape

**Decision**: The guide documents: an EC2 instance (a modest instance size, e.g. 2 vCPU/4GB, is
enough for a single-job Jenkins controller — not prescribing an exact type since actual load isn't
known yet); installing Jenkins LTS via its official package repository, which requires **Java 21**
for the Jenkins controller itself (distinct from, and not to be confused with, the application's own
Java 25 — Gradle's toolchain support means the EC2 box never needs Java 25 installed at all; Gradle
downloads it automatically on first use); the Jenkins Pipeline, Docker Pipeline, NodeJS, Git, and
**Generic Webhook Trigger** plugins (the last one is what actually wires up the two-repos-trigger-
one-job mechanism from research.md #5's own correction — the plain GitHub plugin's push trigger
isn't enough here); a security group opening the port Jenkins' own web UI/webhook receiver listens on; the
initial-admin-password unlock step; and configuring GitHub credentials in Jenkins (a Personal Access
Token or deploy key) so the job can check out all three repositories it touches
(`appointment-scheduler-specs` as its own SCM source, plus `appointment-scheduler-backend` and
`appointment-scheduler-web-ui` as explicit checkout steps within the pipeline — research.md #5),
assumed private by default.

**Rationale**: This is the standard, minimal path to a working self-managed Jenkins controller —
nothing here is specific to this project beyond which plugins the pipeline itself needs (GitHub
trigger, Docker build, Node.js build).

**Alternatives considered**: Running Jenkins itself in a Docker container on the EC2 box instead of
installing it natively — a reasonable alternative not pursued here to keep the guide to one clear
path per FR-006's "ordered, runnable steps," not two.

## 7. CloudBees CI: noted, not detailed (per spec.md FR-008)

**Finding**: CloudBees CI is a commercial Jenkins distribution most commonly run on Kubernetes (EKS)
via its Operations Center, a materially different setup path (a K8s cluster, CloudBees' own
Operators/Helm charts, a commercial license) from the plain-Jenkins-on-EC2 path documented here.

**Decision**: The guide includes one short paragraph naming CloudBees CI as an alternative platform
offering the same Pipeline/`Jenkinsfile` compatibility, with a pointer to CloudBees' own
documentation for its EKS-based setup — not a parallel set of instructions.

**Rationale**: Matches spec.md FR-008 exactly ("briefly note... without fully detailing"); a full
CloudBees CI setup guide would be a materially different, larger feature (its own EKS provisioning,
licensing, Operations Center configuration) that wasn't asked for.
