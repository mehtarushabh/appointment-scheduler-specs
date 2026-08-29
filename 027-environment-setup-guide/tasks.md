---

description: "Task list template for feature implementation"
---

# Tasks: Environment Setup Guide

**Input**: Design documents from `appointment-scheduler-specs/027-environment-setup-guide/`

**Prerequisites**: [plan.md](./plan.md) (required), [spec.md](./spec.md) (required for user stories), [research.md](./research.md), [data-model.md](./data-model.md) (states not applicable), [quickstart.md](./quickstart.md)

**Tests**: Not applicable — this feature's deliverable is documentation, not application code
(plan.md Technical Context: "Testing: N/A"). `quickstart.md`'s manual walkthrough scenarios stand in
for automated tests, per the Testing Standards' explicit allowance for manual, repeatable
verification.

**Organization**: All three user stories add a section to the *same* file
(`appointment-scheduler-specs/README.md`), so — unlike a typical multi-file feature — story tasks
that edit this file are sequential with each other even though they're organized by story below;
only the new `Dockerfile` (a different file) is independently parallelizable.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependency on an incomplete task)
- **[Story]**: Which user story this task belongs to (US1, US2, US3)
- Exact file paths are included in every task description

---

## Phase 1: Setup

**Purpose**: Create the one shared deliverable file every story adds a section to.

- [ ] T001 Create `appointment-scheduler-specs/README.md` with a title, a short overview of the
  four environments (Dev/Demo/Test/Prod) and this project's "one config mechanism: environment
  variables" decision, empty headings for each of the four environment sections in that order, and
  a "See also" link to `appointment-scheduler-backend/README.md` and
  `deployment-environments.md` (FR-005)

## Phase 2: Foundational — not applicable

Nothing blocks all three stories simultaneously: the Dev and Demo sections need nothing beyond the
Phase 1 skeleton, and the one piece Test/Prod specifically needs (the Dockerfile, research.md #2)
is scoped to US3 alone, not a shared prerequisite for US1/US2. Task numbering continues from Phase 1.

---

## Phase 3: User Story 1 - Setting up a local development environment (Priority: P1) 🎯 MVP

**Goal**: The Dev section of `appointment-scheduler-specs/README.md` lists exactly the tools a
developer needs and the ordered commands to reach a working local backend, frontend, database, and
S3 stand-in, linking into the existing detailed LocalStack/Postgres steps rather than repeating them.

**Independent Test**: Follow the Dev section's tool list and commands, in order, with no other
document open, and confirm each one succeeds and the description in quickstart.md Scenario 1 holds.

### Implementation for User Story 1

- [ ] T002 [US1] Write the Dev section in `appointment-scheduler-specs/README.md`: tool list (Java
  25 via the Gradle toolchain, Node.js compatible with Angular 21, npm 11.16.0, Docker, PostgreSQL
  16 — versions from research.md #1) with a one-line reason for each; ordered commands for database
  setup, `./gradlew bootRun`, `npm start`, linking into
  `appointment-scheduler-backend/README.md`'s existing "Local Development" section for the
  LocalStack S3 steps rather than repeating them (FR-005). Depends on T001 (same file)
- [ ] T003 [US1] Validate the Dev section against `quickstart.md` Scenario 1: run every command in
  the section as written on this machine and confirm each succeeds; review the tool list against
  what `appointment-scheduler-backend/README.md` and
  `appointment-scheduler-web-ui/package.json` actually require. (This machine already has
  the tools installed, so this is a command-correctness check, not a literal clean-machine
  install — call that out plainly in the completion note rather than overstating what was
  verified.) Stop any local dev server started for this check once done (Constitution Development
  Workflow & Quality Gates). Depends on T002

**Checkpoint**: A developer can go from a clean machine to a working Dev environment using only the
README's Dev section.

---

## Phase 4: User Story 2 - Setting up the Demo environment (Priority: P2)

**Goal**: The Demo section lists exactly the tools needed on a fresh Ubuntu machine and the ordered
commands to reach an unattended, local-network-reachable instance (systemd-managed backend, nginx
serving the built frontend and reverse-proxying `/api/`), matching the architecture already decided
in `deployment-environments.md`.

**Independent Test**: Hand the Demo section to someone with a fresh Ubuntu machine and confirm they
reach an application reachable from another machine on the same network, per quickstart.md
Scenario 2.

### Implementation for User Story 2

- [ ] T004 [US2] Write the Demo section in `appointment-scheduler-specs/README.md`: tool list
  (PostgreSQL, Docker for LocalStack, nginx — research.md #3) with a one-line reason for each;
  ordered commands for local Postgres/LocalStack setup (linking to
  `appointment-scheduler-backend/README.md`'s LocalStack steps, run on the Ubuntu box
  itself), `./gradlew bootJar` + a systemd unit + `EnvironmentFile`, `npm run build` + the nginx
  document-root/`try_files`/`/api/` proxy config — linking to `deployment-environments.md`'s
  Demo section for the underlying architecture rationale rather than re-deriving it (FR-005,
  research.md #3). Depends on T002 (same file, sequential after the Dev section)

- [ ] T005 [US2] Validate the Demo section against `quickstart.md` Scenario 2: this session has no
  Ubuntu machine available, so this is a careful desk-check — cross-check every command and path
  against `deployment-environments.md`'s already-established Demo guidance for consistency,
  and confirm the systemd unit/nginx config snippets are syntactically well-formed. State plainly in
  the completion note that this wasn't executed against a real machine. Depends on T004

**Checkpoint**: Dev and Demo sections both stand on their own; Demo doesn't require re-reading Dev's
section for anything beyond what it explicitly links to.

---

## Phase 5: User Story 3 - Setting up Test and Prod on AWS (Priority: P3)

**Goal**: The Test/Prod section lists the AWS-side tooling needed (AWS CLI) and the ordered
commands to build/push/deploy the backend and build/sync/invalidate the frontend against
already-provisioned AWS resources, using placeholder resource identifiers and linking to
`deployment-environments.md`'s property table for the exact configuration values.

**Independent Test**: With a Test (or Prod) environment's AWS resources already provisioned, follow
the section's commands and confirm every application-level configuration value needed is named
(quickstart.md Scenario 3), and that the commands are explicit about which environment/account
they target (quickstart.md Scenario 4).

### Implementation for User Story 3

- [ ] T006 [P] [US3] Create `appointment-scheduler-backend/Dockerfile` (research.md #2): a
  two-stage build — a Gradle stage running `./gradlew bootJar`, then an `eclipse-temurin:25-jre`
  runtime stage that copies just the resulting jar and runs it. A different file from
  `appointment-scheduler-specs/README.md`, so independent of T001-T005

- [ ] T007 [US3] Write the Test/Prod section in `appointment-scheduler-specs/README.md`: AWS CLI as
  the one additional tool, configured with credentials scoped to that environment; ordered commands
  for `docker build`/`docker push` (referencing the new `Dockerfile` from T006) to ECR, an ECS
  service redeploy, `npm run build` + `aws s3 sync` for the frontend, and a CloudFront invalidation —
  using obviously-named placeholders for resource identifiers, not invented-looking real ones
  (research.md #4); a command for confirming the active AWS CLI profile/account before running
  anything destructive (quickstart.md Scenario 4); a link to `deployment-environments.md`'s
  property table for the exact configuration values each environment needs rather than repeating it
  (FR-005), and an explicit statement that provisioning the AWS resources themselves is out of scope
  here (FR-006). Depends on T004 (same file, sequential after the Demo section) and T006 (needs the
  Dockerfile's actual path/stage to reference correctly)

- [ ] T008 [US3] Validate the Test/Prod section against `quickstart.md` Scenarios 3 and 4: this
  session has no live Test/Prod AWS environment available, so this is a command-shape review —
  confirm every AWS CLI command is syntactically valid, every placeholder is clearly marked as a
  placeholder (not a plausible-looking fake resource name), and the profile/account-confirmation
  step actually precedes every deploy command in the section. State plainly in the completion note
  that this wasn't executed against a real AWS account. Depends on T007

**Checkpoint**: All three environment sections are independently followable and none silently
depends on another beyond its own explicit links (FR-004).

---

## Phase 6: Polish & Cross-Cutting Concerns

**Purpose**: Whole-document consistency check, since every story above edited the same file.

- [ ] T009 Read `appointment-scheduler-specs/README.md` end-to-end and confirm: each of the four
  sections is independently followable (FR-004); nothing already documented in
  `appointment-scheduler-backend/README.md` or `deployment-environments.md` is
  repeated rather than linked (FR-005); tool versions match research.md #1 exactly
- [ ] T010 Confirm no local dev server started for T003's validation was left running (Constitution
  Development Workflow & Quality Gates)

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies — creates the shared file every story edits.
- **Foundational (Phase 2)**: Not applicable — see note above.
- **User Story 1 (Phase 3)**: Depends on Phase 1 (T001). No dependency on US2/US3.
- **User Story 2 (Phase 4)**: Depends on US1's T002 only because both edit the same file
  sequentially — not a content dependency (FR-004 still holds: Demo's *content* stands alone).
- **User Story 3 (Phase 5)**: Depends on US2's T004 for the same same-file reason, plus its own
  T006 (Dockerfile).
- **Polish (Phase 6)**: Depends on all three stories being complete.

### Parallel Opportunities

- T006 (the Dockerfile) is the only task in this feature that can run in parallel with anything —
  it's a different file from every other task, so it can happen any time before T007 needs it.
- Every other implementation task edits `appointment-scheduler-specs/README.md` and is therefore
  sequential, regardless of story boundaries.

---

## Implementation Strategy

### MVP First — User Story 1

1. Complete Phase 1 (T001) and Phase 3 (T002-T003) — the Dev section is independently useful the
   moment it lands, even before Demo/Test/Prod exist.
2. **STOP and VALIDATE**: quickstart.md Scenario 1.
3. Add User Story 2 (Phase 4), validate (Scenario 2), then User Story 3 (Phase 5), validate
   (Scenarios 3-4).
4. Complete Phase 6 (whole-document consistency pass).

---

## Notes

- [P] applies to exactly one task in this feature (T006) — every other task shares one file.
- [Story] labels map each task to spec.md's three user stories for traceability.
- T003/T005/T008 each document plainly what was and wasn't actually executed, rather than implying
  a level of live verification this session couldn't perform (no clean machine, no Ubuntu box, no
  live AWS Test/Prod account) — matching this project's own precedent of stating verification-method
  limitations honestly rather than glossing over them.
- Commit after each task or logical group.
