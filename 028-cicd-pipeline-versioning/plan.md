# Implementation Plan: CI/CD Pipeline & Automatic Versioning

**Branch**: `028-cicd-pipeline-versioning` | **Date**: 2026-08-29 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `appointment-scheduler-specs/028-cicd-pipeline-versioning/spec.md`

**Note**: This template is filled in by the `/speckit-plan` command; its definition describes the execution workflow.

## Summary

A `Jenkinsfile` at the root of the `appointment-scheduler-specs` repo (backend and frontend are
separate sibling repos, not subdirectories of one monorepo — research.md #5) that, on a push to
either the `appointment-scheduler-backend` or `appointment-scheduler-web-ui` repo's `main` branch,
computes one shared version number (Jenkins' own build number, layered onto each app's existing
placeholder version — no committed version file is ever edited), checks out and builds/packages
both the backend (Gradle → jar → Docker image, per this project's Docker/ECS requirement) and the
frontend (`npm run build`) under that same version, and archives both as discoverable build
artifacts — plus a setup guide (`appointment-scheduler-specs/cicd-pipeline-setup.md`) for standing
up the Jenkins controller on an EC2 instance and wiring the two GitHub webhooks that trigger it.

## Technical Context

**Language/Version**: The pipeline itself is a Jenkins Declarative Pipeline (Groovy DSL, in a
`Jenkinsfile`) — no new application language. It orchestrates this project's existing toolchains:
Java 25 (Gradle toolchain, auto-provisioned per build — the Jenkins EC2 box itself does not need
Java 25 pre-installed), Node.js compatible with Angular 21.

**Primary Dependencies**: Jenkins LTS (requires Java 21 as its own controller runtime — separate
from, and not to be confused with, the application's Java 25), the Jenkins Generic Webhook Trigger
plugin (research.md #5's correction — this job's own SCM is a third, unrelated repo, so the plain
GitHub plugin's push trigger can't match it; Generic Webhook Trigger's URL isn't tied to any job's
SCM at all), the Jenkins Pipeline, Docker Pipeline, Git, and NodeJS plugins (the last a managed
Node.js tool installer, so the EC2 box doesn't need Node installed by hand).

**Storage**: N/A — no schema/data change. The version number is never persisted anywhere (not to
the database, not committed to git) — it exists only for the duration of a pipeline run and is
carried by that run's build artifacts (research.md #1).

**Testing**: The one genuine code change (`build.gradle`'s new externally-suppliable version
property, research.md #2) is verified by actually running a local Gradle build with that property
set — a real, executable check, even though it isn't a JUnit test (there's no runtime code path to
unit-test; it only affects how the built artifact is labeled). The `Jenkinsfile` and setup guide
are validated the same way feature 027 validated its own guide: a manual `quickstart.md` walkthrough,
since no live Jenkins-on-EC2 instance is available in this session to exercise end-to-end (stated
plainly rather than overclaimed, matching this project's own precedent).

**Target Platform**: An AWS EC2 instance running the Jenkins controller; the pipeline it runs
targets this project's existing backend (Java/Gradle/Docker) and frontend (Angular/npm) build
outputs.

**Project Type**: Web application (Angular frontend + Spring Boot backend), with a CI/CD pipeline
added on top — no change to the application's own architecture.

**Performance Goals**: N/A.

**Constraints**: MUST NOT edit or commit a version number into `build.gradle`/`package.json` as
part of a normal push (spec.md FR-001 — "no manual editing," and research.md #1 goes further: no
*automatic* commit-back either, to avoid a CI-triggered commit re-triggering the pipeline). MUST
produce a Docker image for the backend, consistent with this project's own Technology Stack
Requirements (Docker image → AWS ECS) — reusing the `Dockerfile` research.md #2 of
`027-environment-setup-guide` already decided on, creating it here only if `026`→`027`'s own
implementation hasn't landed it first (see research.md #4 for how this cross-feature dependency is
handled). MUST NOT include a deploy step (spec.md Assumptions) — packaging/archiving only.

**Scale/Scope**: One `Jenkinsfile`, one small `build.gradle` change, one setup guide document, one
EC2 instance running one Jenkins controller with one pipeline job.

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Principle | Applies? | Assessment |
|---|---|---|
| I. Spec-Driven Development | Yes | This feature has an approved `spec.md`, this `plan.md`, and will get `tasks.md` before the `Jenkinsfile`/guide are written. |
| II. Contract-First Backend | No | No REST endpoint, DTO, or API contract is added or changed. |
| III. Component-Driven Frontend | No | No Angular component, service, or route is added or changed. |
| IV. Data Integrity & Schema Governance | No | No migration or schema change; the version number is never persisted (Technical Context, Storage). |
| V. Test-First & Automated Quality Gates | Modified | The one real code change (`build.gradle`'s version property) is verified by an actual local Gradle build, not a JUnit test (nothing at runtime to test); the `Jenkinsfile`/guide are validated manually via `quickstart.md`, per the same allowance feature 027 already used. |
| VI. Simplicity, Naming Clarity & Proportionate Security | Yes | A single Jenkinsfile and a one-line `build.gradle` change — no Multibranch Pipeline complexity for branches this feature deliberately doesn't version (spec.md Assumptions), no semantic-versioning inference logic that wasn't asked for. |
| Technology Stack Requirements | Yes | The backend is still built with Gradle and shipped as a Docker image for ECS, exactly as required — this feature automates *when* that happens, not *how*. |

No violations — nothing in Complexity Tracking below.

**Post-Phase-1 re-check**: Phase 1 design surfaced two concrete pieces beyond what the summary
implied at Phase 0 — the `build.gradle` property change (research.md #2) and the possible
`Dockerfile` creation depending on `027`'s implementation order (research.md #4). Re-running the
table above against both: the `build.gradle` change is one conditional line, not new architecture,
so Principle VI still holds; the `Dockerfile`, if this feature ends up creating it, is the exact
shape `027`'s own research already specified, not a new design decision — no new violation, no
change to the table above.

## Project Structure

### Documentation (this feature)

```text
appointment-scheduler-specs/028-cicd-pipeline-versioning/
├── plan.md              # This file (/speckit-plan command output)
├── research.md          # Phase 0 output (/speckit-plan command)
├── data-model.md        # Phase 1 output — states "Not applicable" (no entities; see below)
├── quickstart.md        # Phase 1 output — manual validation walkthrough (no live Jenkins available)
├── contracts/           # Not created — no API/interface surface; see below
└── tasks.md             # Phase 2 output (/speckit-tasks command - NOT created by /speckit-plan)
```

`data-model.md` and `contracts/` don't apply (Principle I: stated explicitly rather than silently
omitted) — a version number that's never persisted isn't a data entity, and a Jenkins pipeline
triggered by a GitHub webhook isn't an API contract this project defines (GitHub's webhook payload
format is GitHub's own contract, not this project's).

### Source Code / deliverables (three separate sibling repos — research.md #5)

```text
appointment-scheduler-specs/            # its own repo
├── Jenkinsfile                         # NEW — the pipeline itself; checks out the two repos below
│                                       #   as explicit pipeline steps
└── cicd-pipeline-setup.md              # NEW — Jenkins-on-EC2 setup guide (FR-006/007/008)

appointment-scheduler-backend/          # its own repo
├── build.gradle                        # CHANGED — version reads an externally-suppliable
│                                       #   `appVersion` property (research.md #2)
└── Dockerfile                          # NEW here only if 027 hasn't created it first
                                        #   (research.md #4) — otherwise reused as-is

appointment-scheduler-web-ui/           # its own repo — no file changes; `npm version` at
                                        #   build time needs no source change (research.md #3)
```

**Structure Decision**: The pipeline definition lives at the root of the `appointment-scheduler-specs`
repo as `Jenkinsfile` (Jenkins' own convention for "Pipeline script from SCM") — this project's own
placement rule puts project-specific content there rather than in `project-governance`, and
`appointment-scheduler-specs` is the natural neutral home for a pipeline that's about the backend
and frontend equally rather than living inside either one (research.md #5). The setup guide sits
alongside it in the same repo, following `deployment-environments.md`'s already-established
precedent (added to this same repo earlier in this session) for "how to stand up infrastructure"
documentation, kept as its own file separate from `027`'s own "tools + commands per environment"
`README.md`.

## Complexity Tracking

*No violations — this section is not applicable to this plan.*
