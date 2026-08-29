# Feature Specification: CI/CD Pipeline & Automatic Versioning

**Feature Branch**: `028-cicd-pipeline-versioning`

**Created**: 2026-08-29

**Status**: Draft

**Input**: User description: "Set up a CI/CD pipeline using Jenkins (self-managed on an EC2 instance) that triggers on every push to the project's GitHub repository. The pipeline must build and version the application on every push: bump a single shared version number covering both the backend and frontend (they are always versioned together, e.g. an incrementing build/patch number appended to or replacing the current 0.0.1-SNAPSHOT-style version), then build/package both. Document how to set up this Jenkins-on-EC2 pipeline as a guide, and briefly note CloudBees CI as an alternative Jenkins platform without fully detailing its setup. This is a new, standalone feature separate from 027-environment-setup-guide."

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Every integrated push gets its own version, automatically (Priority: P1)

A developer's change is merged into the main branch. Without anyone manually editing a version
file, the backend and frontend both end up carrying a new, shared version number that's higher than
the previous one, and both are built/packaged under that version. Nobody has to remember to bump a
version as a separate step, and the backend and frontend are never out of sync with each other's
version number.

**Why this priority**: This is the actual operational value of the feature — a project with a lot
of AI-agent-driven, spec-by-spec development already produces frequent merges to main; without
automatic versioning, "which version is actually running" becomes a guessing game almost
immediately.

**Independent Test**: Merge a change to main, watch the pipeline run, and confirm both the backend
and frontend artifacts it produces carry the identical, newly-incremented version number — with no
manual edit to any version-holding file in that change.

**Acceptance Scenarios**:

1. **Given** the backend and frontend are currently at the same version number, **When** a change
   is merged to main, **Then** the pipeline produces new backend and frontend artifacts both
   carrying one new, shared version number higher than before.
2. **Given** a series of merges to main happen one after another, **When** each pipeline run
   completes, **Then** each one's version number is strictly higher than the one before it — no
   duplicates, no gaps introduced by a failed run being silently skipped over inconsistently.
3. **Given** a completed pipeline run, **When** someone looks at its build output or the resulting
   artifacts, **Then** they can tell exactly which version number was applied without guessing or
   cross-referencing a separate log.

---

### User Story 2 - Standing up the Jenkins pipeline on AWS (Priority: P2)

Someone setting up CI/CD for this project for the first time wants a guide to get a working Jenkins
controller running on an EC2 instance, connected to this project's GitHub repository so a push
actually triggers a build, with the versioning and build/package steps from User Story 1 already
wired in.

**Why this priority**: User Story 1's automatic versioning has no way to happen at all until the
pipeline itself exists and is correctly triggered by GitHub — this is the enabling setup work,
naturally P2 to User Story 1's P1 (the actual desired outcome).

**Independent Test**: Follow the guide on a fresh EC2 instance and confirm a subsequent push to
either the backend's or the frontend's GitHub repository triggers a pipeline run that performs the
version bump and build/package steps from User Story 1, with no step in the guide left unexplained
or unrunnable.

**Acceptance Scenarios**:

1. **Given** a fresh EC2 instance and this project's GitHub repositories, **When** the person
   follows the guide's setup steps, **Then** they end up with a Jenkins controller running and
   reachable, with a pipeline configured against them.
2. **Given** that pipeline exists, **When** a push reaches either the backend's or the frontend's
   repository, **Then** the pipeline runs automatically without a person manually starting it.
3. **Given** the guide's own steps, **When** followed in order, **Then** each one succeeds without
   needing an undocumented value, credential, or decision.

---

### Edge Cases

- What happens on the very first pipeline run ever, before any automatic version bump has
  happened? It starts from the version already checked into the backend/frontend build files today
  (`0.0.1-SNAPSHOT` / `0.0.0`) and increments from there — not from zero, and not requiring a
  separate "initialize versioning" step.
- What happens if a pipeline run fails partway through (e.g., the build itself fails after the
  version was already bumped)? The version number for that run is still considered "used" — the
  next successful run bumps again from there rather than reusing or rolling back a failed run's
  number, keeping the scheme simple and strictly monotonic (see Assumptions).
- What happens if two pushes to main happen close together? The pipeline processes them one build
  at a time (queued), so each still gets its own distinct, sequential version — no two runs share a
  number.
- What happens to a push to a branch other than main (e.g., a feature branch mid-development)? It
  does not trigger a version bump — see Assumptions for why this is scoped to main specifically.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: On every push to the main branch, the system MUST automatically determine and apply a
  new version number to the application, with no manual editing of a version-holding file as part
  of a normal push.
- **FR-002**: The applied version number MUST be a single, shared value covering both the backend
  and the frontend — both always carry the identical version, never two different numbers for the
  same push.
- **FR-003**: Each new version number MUST be strictly greater than the previous one, with no
  duplicate or reused number across pipeline runs.
- **FR-004**: The pipeline MUST build and package both the backend and the frontend under that
  push's version number.
- **FR-005**: The version number actually applied to a given pipeline run MUST be discoverable from
  that run's own output or resulting artifacts, without needing to reconstruct it from unrelated
  logs.
- **FR-006**: A setup guide MUST document how to stand up a self-managed Jenkins controller on an
  AWS EC2 instance for this project, as ordered, runnable steps — not just a description of the
  general approach.
- **FR-007**: The guide MUST document configuring the pipeline so a push to either the backend's or
  the frontend's GitHub repository triggers a run automatically, with no person manually starting
  it.
- **FR-008**: The guide MUST briefly note CloudBees CI as an alternative Jenkins platform to the
  EC2-hosted open-source setup, without fully detailing its own setup steps.

### Key Entities

- **Application Version**: A single version identifier shared by the backend and frontend for a
  given pipeline run, strictly increasing across runs, with no meaning attached to its parts beyond
  "later is newer" (not a semantic-versioning statement about the size of the change).

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: 100% of merges to main result in the backend and frontend both carrying one new,
  identical, strictly-higher version number, with zero manual version-editing steps.
- **SC-002**: Given any completed pipeline run, its applied version number can be identified in
  under a minute from that run's own output/artifacts.
- **SC-003**: A person with no prior experience with this project's CI/CD can reach a working
  Jenkins-on-EC2 pipeline, triggered by a real push, using only the setup guide.
- **SC-004**: Across any sequence of pipeline runs, no two runs ever end up with the same version
  number, and no run is silently skipped in a way that produces an unexplained gap.

## Assumptions

- **Trigger scope: main branch only**: "Whenever code is pushed into GitHub" is read as pushes to
  the `main` branch specifically — this project's own Constitution already requires every change to
  go through a pull request (Development Workflow & Quality Gates), so `main` is the branch that
  actually represents integrated, mergeable code; versioning every feature-branch push as well would
  produce a much larger number of versions with no corresponding release meaning. This can be
  revisited if per-push-to-any-branch versioning turns out to be wanted later.
- **Version scheme**: A simple, strictly-increasing build/patch number appended to (or replacing)
  the project's current placeholder version (`0.0.1-SNAPSHOT` in the backend's `build.gradle`,
  `0.0.0` in the frontend's `package.json`) — not a semantic-versioning scheme that tries to infer
  whether a change is major/minor/patch, since nothing in the request asks for that distinction and
  inferring it automatically would need a rule this spec has no basis for choosing.
- **Bump-then-build, not build-then-bump**: The version is decided at the start of a pipeline run,
  before the build/package steps — so even a run that fails partway through has already "spent" its
  version number (see Edge Cases), keeping the numbering scheme simple (one rule, no rollback logic)
  at the cost of an occasional gap-free-but-unreleased version number.
- **Self-managed Jenkins on EC2 is the documented path**: Per this feature's own scoping decision,
  CloudBees CI is mentioned as an alternative platform (FR-008) but its setup is out of this
  feature's depth of coverage — someone choosing CloudBees CI instead follows CloudBees' own
  documentation, not this guide.
- **Relationship to feature 027**: This feature is deliberately separate from
  `027-environment-setup-guide` (that feature's own scope is "what tools/commands to run per
  environment," not "how code gets there automatically"). Where this feature's guide needs to
  reference environment-specific deployment steps (e.g., what the pipeline does after building), it
  links to `deployment-environments.md` and `README.md` (both in this same `appointment-scheduler-specs`
  repo) rather than repeating them.
- **No deployment step included**: This feature covers triggering, versioning, and building/
  packaging the application on every push to main — it does not extend the pipeline to also deploy
  the built artifacts to Test/Prod; that remains a manual or separately-specified step, consistent
  with 027's own out-of-scope boundary around AWS resource provisioning.
- **Three separate GitHub repositories, not one**: Discovered during planning (`/speckit-plan`'s
  research.md #5) — `appointment-scheduler-specs`, the backend, and the frontend are independent git
  repositories, not subfolders of one repo. This spec's "the project's GitHub repository" (singular,
  as originally requested) is superseded by "the backend's and the frontend's repositories" wherever
  it appears above — kept visible here rather than silently rewritten, per this project's own
  Constitution (Principle I). The single-shared-version guarantee (FR-002) still holds exactly: see
  research.md #5 for how one pipeline, triggered by either repo's push, achieves that across two
  repos.
