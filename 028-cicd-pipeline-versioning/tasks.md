---

description: "Task list template for feature implementation"
---

# Tasks: CI/CD Pipeline & Automatic Versioning

**Input**: Design documents from `appointment-scheduler-specs/028-cicd-pipeline-versioning/`

**Prerequisites**: [plan.md](./plan.md) (required), [spec.md](./spec.md) (required for user stories), [research.md](./research.md), [data-model.md](./data-model.md) (states not applicable), [quickstart.md](./quickstart.md)

**Tests**: Not automated in the JUnit sense (plan.md Technical Context) — `quickstart.md`'s two
executable scenarios (local Gradle/npm checks) and three review-based scenarios (Jenkinsfile,
guide, build-number-reset risk) stand in, per the same allowance feature 027 already used.

**Organization**: Tasks are grouped by user story, and span **three separate sibling git
repositories** (`appointment-scheduler-specs`, `appointment-scheduler-backend`,
`appointment-scheduler-web-ui` — research.md #5), not subfolders of one repo. Unlike 027 (which had
every story edit one shared file), this feature's two stories mostly touch different files
(`build.gradle`/`Dockerfile` in the backend repo, `Jenkinsfile`/`cicd-pipeline-setup.md` in this
specs repo for US1/US2 respectively) — but US2's guide needs to accurately describe US1's finished
`Jenkinsfile`, so it's sequenced after US1 completes rather than being truly parallel.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependency on an incomplete task)
- **[Story]**: Which user story this task belongs to (US1, US2)
- Exact file paths are included in every task description

---

## Phase 1: Setup — not applicable

No shared infrastructure beyond what each story's own tasks create. Task numbering starts at
Phase 3.

## Phase 2: Foundational — not applicable

US1 (the versioning mechanism) and US2 (the setup guide) are two largely independent deliverables —
neither blocks the other from starting, even though US2's content is most accurate once US1 is
finished (see Dependencies below).

---

## Phase 3: User Story 1 - Every integrated push gets its own version, automatically (Priority: P1) 🎯 MVP

**Goal**: A `Jenkinsfile` that computes one shared version from Jenkins' own build number and
applies it to both the backend (Gradle/Docker) and frontend (npm) builds, without ever committing a
version change back to git.

**Independent Test**: Run the `build.gradle`/`npm version` mechanism locally (quickstart.md
Scenarios 1-2) and review the finished `Jenkinsfile` against Scenario 3's checklist — this session
has no live Jenkins to actually trigger a push-driven run against, stated plainly rather than
overclaimed.

### Implementation for User Story 1

- [X] T001 [US1] Change the version line in `appointment-scheduler-backend/build.gradle` (its own
  sibling repo, not a subfolder of this one) to
  `version = project.hasProperty('appVersion') ? project.appVersion : '0.0.1-SNAPSHOT'`
  (research.md #2)
- [X] T002 [US1] Verify T001 per quickstart.md Scenario 1: run
  `./gradlew.bat build -PappVersion=0.0.1-test123 -x test` in the `appointment-scheduler-backend`
  repo and confirm the built jar is named with that version; run it again with no `-PappVersion`
  flag and confirm it falls back to `0.0.1-SNAPSHOT`. Depends on T001
- [X] T003 [P] [US1] Check whether `appointment-scheduler-backend/Dockerfile` already exists (i.e.,
  whether `027-environment-setup-guide` was implemented first). If missing, create it per that
  feature's research.md #2 shape: a two-stage build — a Gradle stage running `./gradlew bootJar`,
  then an `eclipse-temurin:25-jre` runtime stage copying just the resulting jar (research.md #4 of
  this feature). A different file from T001/T002 — independent of them.
  **Outcome**: already existed (from an early feature-001 commit, predating both 027 and this
  feature) — a two-stage `amazoncorretto:25-alpine` build that wildcard-copies the built jar
  (`COPY --from=build .../*.jar app.jar`), so it's indifferent to the jar's version-suffixed
  filename. Reused as-is, no changes needed — the version is carried entirely by the outer
  `docker build -t image:$APP_VERSION` tag, not anything inside the image.
- [ ] T004 [US1] Create `Jenkinsfile` at the root of this `appointment-scheduler-specs` repo
  (research.md #5 — no single "repository root" spans all three repos, so it lives here per this
  project's own placement rule): a Declarative Pipeline, triggered by **two** GitHub webhooks — one
  on `appointment-scheduler-backend`, one on `appointment-scheduler-web-ui` — either of which starts
  the same run; scoped to build only when the triggering push was to that repo's `main`; explicit
  checkout steps pulling `appointment-scheduler-backend` and `appointment-scheduler-web-ui` into
  subdirectories of the workspace (this Jenkinsfile's own repo doesn't contain either app); computes
  `APP_VERSION` from `env.BUILD_NUMBER` layered onto the existing placeholder base version
  (research.md #1); a backend stage running `./gradlew build -PappVersion=$APP_VERSION` then
  `docker build -t appointment-scheduler-backend:$APP_VERSION .` against the `Dockerfile` from T003
  (image built and tagged, never pushed — no deploy step, spec.md Assumptions); a frontend stage
  running `npm ci`, `npm version $APP_VERSION --no-git-tag-version --allow-same-version`,
  `npm run build`; archives both the built jar and the frontend `dist/` output as Jenkins build
  artifacts (research.md #1). Depends on T001, T003
- [ ] T005 [P] [US1] Verify the frontend versioning step per quickstart.md Scenario 2: in the
  `appointment-scheduler-web-ui` repo, run
  `npm version 0.0.1-test123 --no-git-tag-version --allow-same-version`, confirm `package.json`
  changes only in the working tree (`git status`), then discard with `git checkout -- package.json`.
  Independent of T004 — exercises the same command the Jenkinsfile runs, not the Jenkinsfile itself
- [ ] T006 [US1] Review the finished `Jenkinsfile` against quickstart.md Scenario 3's checklist
  (version never read from/written to a committed file; the identical version reaches both stages;
  the Docker image is tagged but never pushed; the pipeline only acts on `main`) — no live Jenkins
  is available this session to actually run it, so this is a code review, stated as such. Depends on
  T004

**Checkpoint**: The versioning mechanism itself — `build.gradle`, the `Dockerfile`, and the
`Jenkinsfile` — is complete and verified everywhere verification doesn't require a live Jenkins/AWS
resource.

---

## Phase 4: User Story 2 - Standing up the Jenkins pipeline on AWS (Priority: P2)

**Goal**: A setup guide (`cicd-pipeline-setup.md`, in this same `appointment-scheduler-specs` repo)
that takes someone from a fresh EC2 instance to a working Jenkins controller with a pipeline job
running the `Jenkinsfile` from User Story 1, triggered automatically by the two GitHub webhooks.

**Independent Test**: Review the guide end-to-end against quickstart.md Scenario 4's completeness
checklist — no EC2 instance was provisioned this session to literally follow it (a real, costed AWS
resource isn't stood up as a side effect of writing documentation), stated plainly.

### Implementation for User Story 2

- [ ] T007 [US2] Write `cicd-pipeline-setup.md` in this `appointment-scheduler-specs` repo
  (research.md #6): an EC2 instance sizing/AMI recommendation; installing Jenkins LTS (Java 21 for
  the controller itself, explicitly called out as distinct from the application's own Java 25,
  which Gradle's toolchain provisions automatically); the GitHub, Pipeline, Docker Pipeline, and
  NodeJS plugins; the security-group/port change needed for the web UI and webhook receiver; the
  initial-admin-password unlock step; configuring GitHub credentials covering all three repos (a
  Personal Access Token or deploy key, assuming private repositories); creating a Pipeline job
  ("Pipeline script from SCM", SCM = this `appointment-scheduler-specs` repo) pointed at `main`,
  reading the `Jenkinsfile` from T004; configuring **both** GitHub webhooks (one on
  `appointment-scheduler-backend`, one on `appointment-scheduler-web-ui`) pointed at that same job
  (research.md #5); a short paragraph noting CloudBees CI as an alternative Jenkins platform with a
  pointer to its own docs, not fully detailed (FR-008, research.md #7); and the build-number-reset
  risk/mitigation from quickstart.md Scenario 5. Depends on T004, T006 (describes the finished,
  reviewed `Jenkinsfile` accurately)
- [ ] T008 [US2] Review `cicd-pipeline-setup.md` against quickstart.md Scenario 4's completeness
  checklist (every step concrete and ordered; nothing left as "configure appropriately") — no EC2
  instance was provisioned this session to literally execute it, stated as such. Depends on T007

**Checkpoint**: The guide accurately documents standing up and wiring the exact pipeline built in
Phase 3.

---

## Phase 5: Polish & Cross-Cutting Concerns

**Purpose**: Since US1 and US2 were written as two separate deliverables, confirm they actually
agree with each other.

- [ ] T009 Cross-check `cicd-pipeline-setup.md` against the actual `Jenkinsfile`: the plugin list in
  the guide matches what the `Jenkinsfile` actually needs (GitHub trigger, Docker build, NodeJS),
  the job type/branch-scoping described matches what T004 actually implemented, and both webhooks'
  description is consistent with how T004 expects to be invoked. Depends on T006, T008

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup / Foundational (Phases 1-2)**: Not applicable — see notes above.
- **User Story 1 (Phase 3)**: No dependency on US2.
- **User Story 2 (Phase 4)**: Depends on US1's `Jenkinsfile` (T004) being finished and reviewed
  (T006) so the guide describes the real, final pipeline rather than a moving target.
- **Polish (Phase 5)**: Depends on both stories being complete.

### Within User Story 1

- T002 depends on T001 (verifies the change it makes).
- T003 is independent of T001/T002 (different file) — parallel.
- T004 depends on T001 and T003 (references both the `appVersion` property and the `Dockerfile`).
- T005 is independent of T004 (exercises the same command standalone, not through the Jenkinsfile) —
  parallel with T004.
- T006 depends on T004 (reviews the file it produced).

### Parallel Opportunities

- T003 (Dockerfile) alongside T001-T002 (build.gradle) — different files, no shared dependency.
- T005 (npm version check) alongside T004 (writing the Jenkinsfile) — different files, and T005
  doesn't need T004 to exist first.

---

## Implementation Strategy

### MVP First — User Story 1 (the versioning mechanism itself)

1. Complete Phase 3 (T001-T006) — the actual automatic-versioning behavior this feature exists for.
2. **STOP and VALIDATE**: quickstart.md Scenarios 1, 2, and 3.
3. Complete Phase 4 (T007-T008) — the guide for running Phase 3's pipeline on real infrastructure.
4. Complete Phase 5 (T009) — whole-feature consistency check.

---

## Notes

- [P] applies to T003 and T005 — every other task either depends on a same-story predecessor or is
  the single task in its own lane (T007 is technically its own file but depends on US1's content
  being finished, so it isn't marked [P]).
- [Story] labels map every implementation task to spec.md's two user stories for traceability.
- T002, T005, T006, and T008 each state plainly what was and wasn't actually executed (no live
  Jenkins instance, no EC2 resource provisioned this session) rather than implying a level of
  verification this session couldn't perform — matching this project's own established precedent
  (features 026 and 027) of being honest about verification-method limitations.
- Commit after each task or logical group.
