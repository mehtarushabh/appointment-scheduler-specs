---

description: "Task list template for feature implementation"
---

# Tasks: Patient Management (List, Detail, and Modal Add)

**Input**: Design documents from `appointment-scheduler-specs/006-patient-management-modal/`

**Prerequisites**: plan.md (required), spec.md (required for user stories), research.md,
quickstart.md. No `data-model.md` or `contracts/` exist for this feature — it is frontend-only (see
plan.md); the existing `GET/POST /clinics/{clinicId}/patients` endpoints (including create-or-link)
need no changes.

**Tests**: Constitution Principle V requires tests be written before or alongside new frontend
behavior, and fail before the implementation that makes them pass — every implementation task below
is preceded by its own failing test task, following the codebase's existing co-located `.spec.ts`
pattern established in Feature 005 (`doctor-list.component.spec.ts`, `add-doctor-dialog.component.spec.ts`).

**Organization**: Tasks are grouped by user story to enable independent implementation and testing
of each story.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (e.g., US1, US2, US3)
- Include exact file paths in descriptions

## Path Conventions

All paths are under `modules/appointment-scheduler-web-ui/`, the existing frontend project from
Feature 001. No backend paths appear in this feature (no backend changes — see plan.md).

---

## Phase 1: Setup (Shared Infrastructure)

**No tasks.** This feature adds no new dependency, package, or project configuration: `MatDialog`
is already in active use (Feature 005's `AddDoctorDialogComponent`), and `MatTableModule`,
`PatientOnboardingService`, `NotificationService`, and `AddressFormComponent`/
`createAddressFormGroup` are all already in place from Features 001/004.

---

## Phase 2: Foundational (Blocking Prerequisites)

**No tasks.** As with Feature 005, no artifact here is a shared prerequisite that would block more
than one user story — User Stories 1–3 below are the entirety of this feature's work. They do
converge on the same three files — `patient-list.component.ts/.html/.spec.ts` — which affects task
sequencing within a single developer's work, but that is a file-based ordering concern noted in
Dependencies below, not a separate blocking phase.

---

## Phase 3: User Story 1 - Clinic Admin sees the patient's full detail by clicking their row (Priority: P1) 🎯 MVP

**Goal**: Clicking a patient's row in the Patients table expands it in place to show the patient's
full details (first name, last name, email, date of birth, address); clicking again collapses it;
multiple rows expand/collapse independently — reusing the row-expansion pattern already proven
twice (`SystemAdminHomeComponent`, `DoctorListComponent`, research.md #3).

**Independent Test**: Log in as a Clinic Admin with at least one patient registered, open the
Patients page, click a row, and confirm full details appear in place without navigating away —
quickstart.md Scenario 5.

### Tests for User Story 1

> **NOTE: Write these tests FIRST, ensure they FAIL before implementation**

- [X] T001 [P] [US1] Update `modules/appointment-scheduler-web-ui/src/app/onboarding/patient-onboarding/patient-list.component.spec.ts`: add tests covering — clicking a row expands it to show full details (email, date of birth, full address); clicking the same row again collapses it; expanding two different rows leaves both expanded independently

### Implementation for User Story 1

- [X] T002 [US1] In `modules/appointment-scheduler-web-ui/src/app/onboarding/patient-onboarding/patient-list.component.ts`, add an `expandedIds` signal (`ReadonlySet<string>`) and a `toggle(patient)` method, mirroring `doctor-list.component.ts`'s pattern; in `patient-list.component.html`, add `multiTemplateDataRows` to the `mat-table`, an `expandedDetail` column (email, date of birth, full address — no specialty, unlike Doctors), and a second `matRowDef` bound to it with `[hidden]="!isExpanded(patient)"` and `(click)="toggle(patient)"` on the main row, making T001 pass (depends on T001) — verified: 24/24 test files, 79/79 tests pass
- [ ] T003 [US1] Execute `appointment-scheduler-specs/006-patient-management-modal/quickstart.md` Scenario 5 (all 3 steps) against the running app and confirm every expectation (depends on T002)

**Checkpoint**: User Story 1 is fully functional and independently testable — a Clinic Admin can
view any patient's full details from the Patients page.

---

## Phase 4: User Story 2 - Clinic Admin adds a patient from a pop-up without leaving the Patients page (Priority: P1) 🎯 MVP

**Goal**: An "Add a new patient" button at the top right of the Patients page opens a pop-up: a
fields step (first name, last name, email, date of birth, address) followed by a confirm step
showing everything entered, which the Clinic Admin must explicitly confirm before the patient is
actually created or linked (research.md #1, #3, #4). Success/failure feedback reuses the existing
toast mechanism (Feature 004), unchanged whether the server created a new Patient or linked an
existing one from another clinic. The now-fully-superseded full-page add-patient form and its
`/patients/new` route are removed.

**Independent Test**: Log in as a Clinic Admin, open the Patients page, click "Add a new patient,"
go through fields → confirm → Confirm, and verify the new patient appears in the table with a
success toast, all without a full-page navigation — quickstart.md Scenarios 2, 3, and 4.

### Tests for User Story 2

> **NOTE: Write these tests FIRST, ensure they FAIL before implementation**

- [X] T004 [P] [US2] Create `modules/appointment-scheduler-web-ui/src/app/onboarding/patient-onboarding/add-patient-dialog/add-patient-dialog.component.spec.ts` covering: submitting the fields step with a missing/invalid field stays on that step and surfaces the error; submitting a complete valid set of fields moves to the confirm step showing exactly those values, with `PatientOnboardingService.onboardOrLinkPatient` NOT yet called; clicking "Back" from the confirm step returns to the fields step with every previously entered value still present; clicking "Cancel" (at either step) calls `MatDialogRef.close()` with no result and no service call; clicking "Confirm" calls `onboardOrLinkPatient`, and on success (regardless of whether the service resolves a newly-created or a linked-existing patient — both are simply the `next` callback, per research.md #4) calls `NotificationService.success(...)` naming the patient and calls `MatDialogRef.close(patient)`; on failure calls `NotificationService.error(...)` with the server's message and returns to the fields step with the entered values still intact (FR-009) — includes a dedicated test for the linked-existing-patient case (FR-008)
- [X] T005 [US2] Create `modules/appointment-scheduler-web-ui/src/app/onboarding/patient-onboarding/add-patient-dialog/add-patient-dialog.component.ts` + `.html`: a `MatDialog`-hosted component with a single reactive form (same field shape as the retired full-page form, reusing `createAddressFormGroup`/`AddressFormComponent`; no specialty field) and a `step` signal (`'fields' | 'confirm'`); fields step renders the form; confirm step renders a typed `summary` view read-only with Confirm/Back/Cancel actions; only the Confirm action calls `PatientOnboardingService.onboardOrLinkPatient()`; provide `provideNativeDateAdapter()` directly on the component (Feature 005's `NG0201` fix — not a `MatNativeDateModule` import), making T004 pass (depends on T004)
- [X] T006 [P] [US2] Update `modules/appointment-scheduler-web-ui/src/app/onboarding/patient-onboarding/patient-list.component.spec.ts`: add tests covering — clicking "Add a new patient" opens `AddPatientDialogComponent` via `MatDialog.open(...)`; when the dialog's `afterClosed()` emits a patient, it is appended to the displayed `patients()` list without re-fetching; when it emits `undefined` (cancelled), the list is unchanged — verified together with T005: 24/24 test files, 79/79 tests pass

### Implementation for User Story 2

- [X] T007 [US2] In `patient-list.component.html`, add an "Add a new patient" button at the top right of the page (wrapped in a `.header` flex row, new `patient-list.component.scss` mirroring `doctor-list.component.scss`); in `patient-list.component.ts`, inject `MatDialog` and open `AddPatientDialogComponent` on click, subscribing to `afterClosed()` to append a returned patient to the `patients()` signal, making T006 pass (depends on T005, T006)
- [X] T008 [US2] Remove `modules/appointment-scheduler-web-ui/src/app/onboarding/patient-onboarding/patient-onboarding-form.component.ts`, `.html`, and `.spec.ts` — superseded by `add-patient-dialog`; nothing references them once the dialog is wired in (depends on T007)
- [X] T009 [US2] Remove the `patients/new` route entry (`canMatch: [roleGuard('CLINIC_ADMIN')]`, `loadComponent: PatientOnboardingFormComponent`) from `modules/appointment-scheduler-web-ui/src/app/app.routes.ts` (depends on T008) — verified: 23/23 test files, 77/77 tests pass after removal
- [ ] T010 [US2] Execute `appointment-scheduler-specs/006-patient-management-modal/quickstart.md` Scenarios 2, 3, and 4 (add, link-from-another-clinic, failure/dismissal) against the running app and confirm every expectation (depends on T009)

**Checkpoint**: User Stories 1 and 2 both work independently — a Clinic Admin can view patient
details and add (or link) a new patient entirely from the Patients page.

---

## Phase 5: User Story 3 - Clinic Admin reaches the Patients page and sees every patient's basic info at a glance (Priority: P2)

**Goal**: Confirm the existing "Patients" nav link and table baseline (FR-001, FR-002 — already
built in Features 001/003) still hold, and close the one real gap: a clear empty state when the
clinic has zero patients (FR-011), which does not exist in the current
`patient-list.component.html`.

**Independent Test**: Log in as a Clinic Admin with zero patients registered, click "Patients," and
confirm a clear empty-state message appears instead of an empty table — quickstart.md Scenario 1.

### Tests for User Story 3

> **NOTE: Write this test FIRST, ensure it FAILS before implementation**

- [X] T011 [P] [US3] Update `patient-list.component.spec.ts`: add a test covering — when `listPatients` returns an empty array, a clear empty-state message renders instead of an empty/missing table — verified: 23/23 test files, 77/77 tests pass

### Implementation for User Story 3

- [X] T012 [US3] In `patient-list.component.html`, add an `@if (patients().length === 0)` empty-state message (mirroring `doctor-list.component.html`'s existing empty-state treatment), making T011 pass (depends on T011). No change is needed for FR-001 (the "Patients" nav link, Feature 003) or FR-002 (first/last name columns) — both already exist. Note: this markup was already added alongside T007's header/button restructuring of `patient-list.component.html`; T011 is the test that confirms it.
- [ ] T013 [US3] Execute `appointment-scheduler-specs/006-patient-management-modal/quickstart.md` Scenario 1 (both steps) against the running app and confirm every expectation (depends on T012)

**Checkpoint**: All three user stories now work independently — the Patients page is fully
self-contained for viewing, detailing, and adding (or linking) patients.

---

## Phase 6: Polish & Cross-Cutting Concerns

**Purpose**: Final regression pass across all three stories together.

- [X] T014 Run the full frontend test suite (`ng test` in `modules/appointment-scheduler-web-ui`) and confirm everything passes together, including every new/updated spec from US1–US3 — verified: 23/23 test files, 77/77 tests pass; `ng build` also confirmed clean
- [X] T015 [P] Run `npm run stylelint` in `modules/appointment-scheduler-web-ui` and confirm the new dialog and expanded-row markup introduce zero hardcoded colors (Feature 002's drift guard, already restored to zero violations during Feature 005, still holds) — verified: zero violations
- [ ] T016 Execute `appointment-scheduler-specs/006-patient-management-modal/quickstart.md`'s "Cross-cutting checks" section (no dead `/patients/new` route, theme conformance, toast styling consistency with Features 004/005, date picker opens without `NG0201`) as a final combined regression pass across all three stories

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)** and **Foundational (Phase 2)**: No tasks — see notes above.
- **User Story 1 (Phase 3)**: No dependency on Setup/Foundational content (there is none) and no
  dependency on User Stories 2–3's content.
- **User Story 2 (Phase 4)**: No content dependency on User Story 1. Its `add-patient-dialog.*`
  files (T004, T005) are fully independent/new files. Its `patient-list.component.*` edits (T006,
  T007) touch the same files T001/T002 already modified, so must be sequenced after them
  (file-based, not a business dependency).
- **User Story 3 (Phase 5)**: No content dependency on User Stories 1–2. Its
  `patient-list.component.*` edits (T011, T012) touch the same files again, so must be sequenced
  after Phase 4's edits (file-based sequencing).
- **Polish (Phase 6)**: Depends on all three user stories being complete.

### User Story Dependencies

- **User Story 1 (P1)**: No dependency on User Stories 2–3.
- **User Story 2 (P1)**: No dependency on User Story 1's content, only file-sequencing on
  `patient-list.component.*` as noted above.
- **User Story 3 (P2)**: No dependency on User Stories 1–2's content, only file-sequencing.

### Parallel Opportunities

- T001 (US1 test) and T004 (US2 dialog test) touch different files and can be written in parallel.
- T004 and T005 (the whole `add-patient-dialog` component) can be developed independently of
  `patient-list.component.*` work and merged in afterward.
- T015 (stylelint) can run in parallel with T014/T016.
- Because User Stories 1–3 all converge on `patient-list.component.ts/.html/.spec.ts`, a single
  developer should implement them in priority order (US1 → US2 → US3) sequentially rather than in
  parallel branches, to avoid merge conflicts on those three files; only the new
  `add-patient-dialog.*` files (US2) are truly parallelizable against the rest.

---

## Parallel Example: User Stories 1 and 2 (independent files)

```bash
# These can start together — different files, no shared dependency:
Task: "Update patient-list.component.spec.ts with row expand/collapse tests (US1)"
Task: "Create add-patient-dialog.component.spec.ts with fields/confirm/create-or-link tests (US2)"
```

---

## Implementation Strategy

### MVP First (User Stories 1 and 2 — both P1)

1. Complete Phase 3: User Story 1 (T001–T003)
2. Complete Phase 4: User Story 2 (T004–T010)
3. **STOP and VALIDATE**: The Patients page now supports viewing full detail and adding (or
   linking) a patient end-to-end — quickstart.md Scenarios 2–5 all pass
4. User Story 3's empty-state gap (Phase 5) can follow as a fast-follow; it doesn't block the MVP

### Incremental Delivery

1. Add User Story 1 → test independently → patients' full details are viewable
   (quickstart Scenario 5)
2. Add User Story 2 → test independently → adding/linking a patient works end-to-end via the
   pop-up (quickstart Scenarios 2–4) — MVP complete (both P1 stories done)
3. Add User Story 3 → test independently → the empty-clinic case is handled cleanly
   (quickstart Scenario 1)
4. Polish → one final combined regression pass across all three

## Notes

- [P] tasks = different files, no dependencies
- [Story] label maps task to specific user story for traceability
- Every implementation task is preceded by its own test task per Constitution Principle V — write
  the test, confirm it fails, then implement until it passes
- `patient-list.component.ts/.html/.spec.ts` are touched by all three user stories; these edits
  must run sequentially regardless of which stories are otherwise being worked in parallel
- This feature closely mirrors Feature 005 (Doctor Management) — reuse its proven patterns
  (row-expansion, two-step dialog, `provideNativeDateAdapter()`) rather than re-deriving them
- Commit after each task or logical group
- Stop at each phase's checkpoint to validate that story independently before starting the next
