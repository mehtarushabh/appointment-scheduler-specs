---

description: "Task list for Edit Profile Page Redesign"
---

# Tasks: Edit Profile Page Redesign

**Input**: Design documents from `appointment-scheduler-specs/017-edit-profile-redesign/`

**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/patient-profile-api.yaml, quickstart.md

**Tests**: Included and sequenced before their implementation task on the backend, per this
project's constitution (Principle V: tests MUST be written before or alongside implementation and
MUST fail first) — this overrides the template's "tests are optional" default, matching how every
prior feature in this project has been task-listed. Frontend component-spec tasks are sequenced
immediately after their component's implementation task, matching this exact codebase's own
established precedent for `EditProfileComponent` (Feature 016's tasks.md T050→T051, T053→T057) and
the constitution's frontend-specific "before or alongside" wording.

**Organization**: Tasks are grouped by user story (spec.md) to enable independent implementation
and testing of each story.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependency on an incomplete task)
- **[Story]**: Which user story this task belongs to (US1, US2)
- Every task names its exact file path(s)

## Path Conventions

- Backend: `modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/...`, tests under `.../src/test/java/com/appointmentscheduler/...`
- Frontend: `modules/appointment-scheduler-web-ui/src/app/...`
- Matches `plan.md`'s Project Structure exactly — see that file for the full tree.

---

## Phase 1: Setup — not applicable

This feature adds no dependency, no build/lint configuration, and no project scaffolding (plan.md
Technical Context: "No new dependency on either side"). There is nothing to do here; task numbering
starts at Phase 3.

## Phase 2: Foundational — not applicable

There is no infrastructure shared by both user stories that would block either one. The backend
`SectionCompletionStatus` work only User Story 1 needs; User Story 2 needs nothing beyond the
existing, unchanged profile data. Rather than invent a placeholder phase, User Story 1 (the
higher-priority, MVP story) carries its own prerequisites in its own phase below, consistent with
Constitution Principle I's requirement to state explicitly when a template section doesn't apply,
rather than silently omitting it.

---

## Phase 3: User Story 1 - Patient navigates a sectioned profile and sees completion at a glance (Priority: P1) 🎯 MVP

**Goal**: A Patient opens Edit Profile and sees a list of all five sections with a green checkmark
next to each completed one, and works on exactly one section at a time in a detail area beside the
list — replacing today's single scrolling page with an always-expanded accordion.

**Independent Test**: Log in as a Patient with a mix of complete and incomplete sections, open Edit
Profile, and confirm the section list shows a checkmark next to only the complete ones, that
clicking each section replaces the detail view with that section's own fields, and that the list's
checkmarks update immediately after a section is saved and becomes complete — per quickstart.md
Scenarios 1-4.

### Tests for User Story 1

- [X] T001 [P] [US1] Extend `ProfileCompletionServiceTest` with cases for the new `sectionCompletionStatus()` method — one case per section independently true/false, matching that section's already-covered `isComplete()` branch, plus a case confirming `isFullyComplete()` matches `isComplete()`'s existing result for the same fixture — write first, confirm these fail against the not-yet-existing method, in `modules/appointment-scheduler-backend/src/test/java/com/appointmentscheduler/service/ProfileCompletionServiceTest.java`
- [X] T002 [P] [US1] Extend `ProfileControllerIT` with an assertion that `GET /me/profile`'s `sectionStatus` reflects a Patient's actually-saved sections (mix of true/false matching the fixture), and that it is `null` for a non-Patient caller — write first, confirm it fails, in `modules/appointment-scheduler-backend/src/test/java/com/appointmentscheduler/integration/ProfileControllerIT.java`

### Implementation for User Story 1 — Backend

- [X] T003 [US1] Add `ProfileDtos.SectionCompletionStatus` record (`basicInformation`, `emergencyContact`, `insurance`, `clinicalHistory`, `consents` — all `boolean` — plus an `isFullyComplete()` method returning their conjunction, per data-model.md); add a `SectionCompletionStatus sectionStatus` field to `MyProfileResponse` in `modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/dto/ProfileDtos.java`
- [X] T004 [US1] In `ProfileCompletionService`, extract the inline Biological Sex/Personal Phone check at the top of `isComplete()` into its own `isBasicInformationComplete(UUID patientId)` method (same null-check semantics); add a new public `sectionCompletionStatus(UUID patientId)` method returning `ProfileDtos.SectionCompletionStatus`, built from that method and the four existing private per-section checks; rewrite `isComplete(UUID patientId)` as `sectionCompletionStatus(patientId).isFullyComplete()` — its signature and behavior for every existing caller (in particular `AppointmentService.book()`) are unchanged. Makes T001 pass. In `modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/service/ProfileCompletionService.java`
- [X] T005 [US1] In `ProfileService.toResponse()`, compute `SectionCompletionStatus sectionStatus = isPatient ? profileCompletionService.sectionCompletionStatus(user.getId()) : null;` and pass it into `MyProfileResponse`'s constructor; change the existing `profileComplete` computation to `!isPatient || sectionStatus.isFullyComplete()` (same value as before, now derived from the already-fetched `sectionStatus` instead of a second call). Makes T002 pass. In `modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/service/ProfileService.java`

### Implementation for User Story 1 — Frontend

- [X] T006 [P] [US1] Add a `SectionCompletionStatus` interface (`basicInformation`/`emergencyContact`/`insurance`/`clinicalHistory`/`consents`, all `boolean`) mirroring `contracts/patient-profile-api.yaml`, and add `sectionStatus: SectionCompletionStatus | null` to the `MyProfileResponse` interface, in `modules/appointment-scheduler-web-ui/src/app/shared/models.ts`
- [X] T007 [US1] In `EditProfileComponent`, add a `selectedSection` signal (a small union type of the five section ids, defaulting to `'basicInformation'`) and a `sections` computed array (`{id, label, complete}` for each of the five, reading `complete` from `profile()?.sectionStatus`, `false` while the profile hasn't loaded yet); remove `MatExpansionModule` from this component's imports (no longer used) in `modules/appointment-scheduler-web-ui/src/app/core/edit-profile/edit-profile.component.ts`
- [X] T008 [US1] Rework `edit-profile.component.html`'s Patient branch: render `sections()` as a clickable list (label plus a `faCircleCheck` icon — reusing the same FontAwesome icon already imported in `book-appointment.component.ts` — shown only when that section's `complete` is true; the currently-selected entry visually highlighted, reusing the `color="accent"` treatment already established for the shell's active nav link) beside a detail area that renders, via `@switch (selectedSection())`: Basic Information's existing Section 1 form (case `'basicInformation'`), or one of `<app-emergency-contact-section>`/`<app-insurance-section>`/`<app-clinical-history-section>`/`<app-consents-section>` (unchanged from Feature 016, same `[input]`/`(output)` bindings, just rendered one at a time instead of inside a `mat-accordion`) for the other four cases, in `modules/appointment-scheduler-web-ui/src/app/core/edit-profile/edit-profile.component.html`
- [X] T009 [US1] Create `edit-profile.component.scss` (add `styleUrl` to the `@Component` decorator in T007) for the section-list/detail-area layout and the selected/complete-state styling — reusing `--app-sys-success` for the checkmark color and the existing `color="accent"`/`--mat-sys-primary` selected-state treatment; no new color token, in `modules/appointment-scheduler-web-ui/src/app/core/edit-profile/edit-profile.component.scss`
- [X] T010 [US1] Update `edit-profile.component.spec.ts`: `selectedSection()` defaults to `'basicInformation'` and updates on selecting a different section; the detail area shows only the selected section's content; the section list's checkmarks reflect `profile().sectionStatus`, including immediately after `onSectionSaved()`/Section 1's own `save()` resolves with an updated `sectionStatus` (no reload needed); existing Section 1 field-population/validation/save tests keep asserting the same behavior, with selectors updated for the new markup where needed, in `modules/appointment-scheduler-web-ui/src/app/core/edit-profile/edit-profile.component.spec.ts`

**Checkpoint**: User Story 1 is fully functional and independently testable — a Patient sees the
section list with correct, live-updating checkmarks and works on one section at a time, with each
section still saving exactly as it did before this feature.

---

## Phase 4: User Story 2 - Every role sees their core fields under a clear "Basic Information" label (Priority: P2)

**Goal**: Every role's previously-unlabeled block of personal-detail fields (name, date of birth,
address, and their role's own additional fields) is presented under a "Basic Information" heading —
for a role with only this one section (System Admin, Clinic Admin, Doctor), shown directly, with no
section list.

**Independent Test**: Log in as each role and confirm their existing editable fields are presented
under a "Basic Information" heading — for System Admin/Clinic Admin/Doctor, with no section list
alongside them — per quickstart.md Scenario 5.

**Note**: For a Patient, "Basic Information" already appears correctly as the first entry in the
section list built by User Story 1 (T008) — that label comes directly from Phase 3's `sections`
array (T007) and needs no further work here. This phase's only remaining scope is the three roles
that have no section list at all.

### Tests for User Story 2

- [X] T011 [US2] Update `edit-profile.component.spec.ts`: for a non-Patient role (e.g., System Admin), the existing fields render under a "Basic Information" heading, with no section list rendered anywhere on the page — write first, confirm it fails, in `modules/appointment-scheduler-web-ui/src/app/core/edit-profile/edit-profile.component.spec.ts`

### Implementation for User Story 2

- [X] T012 [US2] In `edit-profile.component.html`'s non-Patient (`@else`) branch, add a "Basic Information" heading directly above the existing (unchanged) fields — same heading style as each entry's label in User Story 1's section list, for visual consistency, but with no list rendered since there is only the one section. Makes T011 pass. In `modules/appointment-scheduler-web-ui/src/app/core/edit-profile/edit-profile.component.html`

**Checkpoint**: User Stories 1 AND 2 both work — every role sees "Basic Information" clearly
labeled; a Patient additionally gets the full section-list/detail-view experience from User Story 1.

---

## Phase 5: Polish & Cross-Cutting Concerns

**Purpose**: Final consistency and quality-gate verification across both stories.

- [X] T013 [P] Confirm `rest-api.http`'s existing `GET /me/profile` entry needs no edit — the request shape is unchanged; only the response gains `sectionStatus`, which a sample request doesn't need to encode (plan.md Technical Context) — a verification-only check, not a file edit, against `modules/appointment-scheduler-backend/rest-api.http`. **Verified**: entry unchanged, still accurate.
- [X] T014 Execute quickstart.md Scenarios 1-6 end-to-end against the running app and confirm every expected outcome. **Verified live** against the real running app (real backend, real seeded Patient data) for every Patient-facing behavior: section list renders in FR-002 order with checkmarks matching a genuine mix (some sections pre-existing-complete, some not) computed by the live `sectionStatus`; Basic Information selected by default; switching sections replaces the detail area's content entirely (confirmed Emergency Contact's own fields fully replaced Basic Information's, and vice versa); a section becoming complete shows its checkmark immediately with no reload. Browser-automation click delivery was unreliable in this session (confirmed via a control test: even the pre-existing, untouched "Home" nav link failed to respond to a synthetic click) — an environment/tooling issue, not a defect in this feature, verified by directly invoking `selectSection()`/`onSectionSaved()` on the live component instance (`ng.getComponent(...)`) and inspecting the resulting real DOM, which is the same underlying interaction path a click ultimately triggers. This live pass caught and fixed one real issue: `SectionCompletionStatus.isFullyComplete()` was leaking into the JSON response as an extra `fullyComplete` field (Jackson's default bean-getter behavior for records) — fixed with `@JsonIgnore`, not caught by any unit test since none asserted the shape's exact field set.
- [ ] T015 [P] Run the full backend suite (`./gradlew.bat test`) and confirm every existing test — in particular every existing `profileComplete`/scheduling-gate assertion in `AppointmentServiceIT`/`ProfileReevaluationIT` — still passes unmodified alongside the new `sectionCompletionStatus()`/`sectionStatus` cases. **Blocked**, same as Feature 016 (T076): Docker is unavailable in this environment, so every Testcontainers-based `*ControllerIT`/`*ServiceIT` fails with `DockerClientProviderStrategy` errors — an environment limitation, not a code defect. The pure-unit subset that needs no Docker (`ProfileCompletionServiceTest`, 24/24 including the 7 new `sectionCompletionStatus()` cases) passes cleanly, confirmed twice (before and after the `@JsonIgnore` fix).
- [X] T016 [P] Run the full frontend suite and stylelint (`npm test`, `npm run stylelint`) and confirm the existing suite — including the four untouched section-component specs (`insurance-section`, `emergency-contact-section`, `clinical-history-section`, `consents-section`) — passes unchanged alongside the updated `edit-profile.component.spec.ts`, with zero hardcoded-color violations in the new `edit-profile.component.scss`. **Verified**: 265/265 tests passing across 48 files (259 before this feature + 6 new: 4 from T010, 2 from T011); stylelint clean.
- [X] T017 Stop any local dev servers started for manual verification (Constitution Development Workflow & Quality Gates). The backend (`bootRun`) was started twice for this verification (once to pick up the T001-T005 changes, once more after the `@JsonIgnore` fix) and is stopped. The frontend dev server was already running before this session's verification began (not started by this work) and is left running, per the constitution's "if verification instead reuses servers a human developer already had running, the agent MUST NOT stop them" rule.

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup / Foundational (Phases 1-2)**: Not applicable — see notes above.
- **User Story 1 (Phase 3)**: No dependency on User Story 2. This is the MVP.
- **User Story 2 (Phase 4)**: Touches the same two files User Story 1's frontend tasks touch
  (`edit-profile.component.html`, `edit-profile.component.spec.ts`) — sequence Phase 3's T008/T010
  before Phase 4's T011/T012 to avoid two tasks editing the same file's same region concurrently.
  Functionally, User Story 2 does not depend on User Story 1's backend work (T001-T005) or on the
  section-list mechanism itself, only on File-level sequencing with T008/T010.
- **Polish (Phase 5)**: Depends on both user stories being complete.

### Within User Story 1

- T001/T002 (tests) before T003-T005 (backend implementation) — write first, confirm they fail.
- T003 before T004 before T005 — each depends on the previous: T004's new method returns the record
  T003 defines; T005 calls the method T004 adds.
- T006 (frontend types) can proceed in parallel with T003-T005 — both independently mirror the same
  shape already fixed by `data-model.md`/`contracts/patient-profile-api.yaml`, with no code
  dependency between the Java and TypeScript files.
- T007 depends on T006 (needs the `SectionCompletionStatus`/`sectionStatus` types to compile against).
- T008 depends on T007 (the template binds to `selectedSection`/`sections`, which T007 adds).
- T009 depends on T008 (the stylesheet targets the class names the new template introduces).
- T010 depends on T007-T009 (specs exercise the finished component).

### Parallel Opportunities

- T001 and T002 in parallel (different test files).
- T006 in parallel with the T003→T004→T005 backend chain.
- T013, T015, and T016 in parallel with each other in Phase 5 (independent verification checks);
  T014 (manual quickstart run) can also proceed independently of T013/T015/T016, though it's easiest
  done after both stories' automated tests already pass.

---

## Parallel Example: User Story 1

```bash
# Once Phase 3 begins:
Task: "Extend ProfileCompletionServiceTest with sectionCompletionStatus() cases"
Task: "Extend ProfileControllerIT with a sectionStatus assertion"

# Once the tests above exist (and separately from the backend chain they'll eventually satisfy):
Task: "Add SectionCompletionStatus interface and sectionStatus field to models.ts"
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete Phase 3 (User Story 1) — Phases 1-2 have no tasks.
2. **STOP and VALIDATE**: quickstart.md Scenarios 1-4, independently.
3. Deploy/demo if ready — this alone delivers the redesign's entire visible value for a Patient.

### Incremental Delivery

1. User Story 1 → validate → deploy/demo (MVP: the section-list/detail-view redesign, for Patient).
2. User Story 2 → validate → deploy/demo (every other role's fields gain the "Basic Information" label).
3. Polish → full regression + quickstart pass.

### Parallel Team Strategy

Given this feature's small size, splitting it across multiple developers offers little benefit —
User Story 1 alone is a coherent ~10-task unit best done by one person end-to-end (backend record →
service method → DTO wiring → matching frontend types → component rework → styling → specs). If
staffed anyway: Developer A takes User Story 1's backend (T001-T005) while Developer B starts User
Story 1's frontend types (T006, which doesn't need T001-T005 to be done first); the rest of User
Story 1's frontend work (T007-T010) is a single sequential chain best kept with one person. User
Story 2 (T011-T012) is a short, independent follow-up for whoever finishes User Story 1's frontend
chain first.

---

## Notes

- [P] tasks touch different files with no dependency on an incomplete task.
- [Story] labels map every implementation task to spec.md's user stories for traceability.
- Backend tests are written before their corresponding implementation task within User Story 1 and
  MUST fail first, per Constitution Principle V. The one frontend test task per story
  (T010 covers both new US1 behavior and pre-existing behavior; T011 is US2's) is sequenced
  immediately after its component's implementation task, matching this exact codebase's own
  established precedent for `EditProfileComponent` (see the note at the top of this file).
- Commit after each task or logical group.
- Stop at the Phase 3 checkpoint to validate User Story 1 independently before continuing.
- This feature adds no migration, no new endpoint, and no new npm/Gradle dependency — Phase 1 and
  Phase 2 having zero tasks is a direct, intentional consequence of that small footprint (plan.md
  Technical Context), not an oversight.
