---

description: "Task list template for feature implementation"
---

# Tasks: Doctor Management (List, Detail, and Modal Add)

**Input**: Design documents from `appointment-scheduler-specs/005-doctor-management-modal/`

**Prerequisites**: plan.md (required), spec.md (required for user stories), research.md,
quickstart.md. No `data-model.md` or `contracts/` exist for this feature — it is frontend-only (see
plan.md); the existing `GET/POST /clinics/{clinicId}/doctors` endpoints need no changes.

**Tests**: Constitution Principle V requires tests be written before or alongside new frontend
behavior, and fail before the implementation that makes them pass — every implementation task below
is preceded by its own failing test task, following the codebase's existing co-located `.spec.ts`
pattern (e.g. `system-admin-home.component.spec.ts` in Feature 003).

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

**No tasks.** This feature adds no new dependency, package, or project configuration:
`MatDialogModule` is already available via the existing `@angular/material` dependency (unused
until now), and `MatTableModule`, `DoctorOnboardingService`, `NotificationService`, and
`AddressFormComponent`/`createAddressFormGroup` are all already in place from Features 001/004.

---

## Phase 2: Foundational (Blocking Prerequisites)

**No tasks.** Unlike Feature 003 (which needed a shared shell every home page depended on), no
artifact here is a shared prerequisite that would block more than one user story — User Stories 1–3
below are the entirety of this feature's work. (They do converge on the same three files —
`doctor-list.component.ts/.html/.spec.ts` — which affects task sequencing within a single developer's
work, but that is a file-based ordering concern noted in Dependencies below, not a separate blocking
phase.)

---

## Phase 3: User Story 1 - Clinic Admin sees the doctor's full detail by clicking their row (Priority: P1) 🎯 MVP

**Goal**: Clicking a doctor's row in the Doctors table expands it in place to show the doctor's full
details (first name, last name, email, date of birth, address, specialty); clicking again collapses
it; multiple rows expand/collapse independently — reusing `SystemAdminHomeComponent`'s existing
row-expansion pattern (research.md #2).

**Independent Test**: Log in as a Clinic Admin with at least one doctor onboarded, open the Doctors
page, click a row, and confirm full details appear in place without navigating away — quickstart.md
Scenario 3.

### Tests for User Story 1

> **NOTE: Write these tests FIRST, ensure they FAIL before implementation**

- [X] T001 [P] [US1] Update `modules/appointment-scheduler-web-ui/src/app/onboarding/doctor-onboarding/doctor-list.component.spec.ts`: add tests covering — clicking a row expands it to show full details (email, date of birth, specialty, full address); clicking the same row again collapses it; expanding two different rows leaves both expanded independently

### Implementation for User Story 1

- [X] T002 [US1] In `modules/appointment-scheduler-web-ui/src/app/onboarding/doctor-onboarding/doctor-list.component.ts`, add an `expandedIds` signal (`ReadonlySet<string>`) and a `toggle(doctor)` method, mirroring `system-admin-home.component.ts`'s existing pattern; in `doctor-list.component.html`, add `multiTemplateDataRows` to the `mat-table`, an `expandedDetail` column (email, date of birth, specialty, full address — mirroring `system-admin-home.component.html`'s expanded-row markup), and a second `matRowDef` bound to it with `[hidden]="!isExpanded(doctor)"` and `(click)="toggle(doctor)"` on the main row, making T001 pass (depends on T001) — verified: 23/23 test files, 60/60 tests pass
- [X] T003 [US1] Execute `appointment-scheduler-specs/005-doctor-management-modal/quickstart.md` Scenario 3 (all 3 steps) against the running app and confirm every expectation (depends on T002) — verified live by the requester: all steps pass

**Checkpoint**: User Story 1 is fully functional and independently testable — a Clinic Admin can
view any doctor's full details from the Doctors page.

---

## Phase 4: User Story 2 - Clinic Admin adds a doctor from a pop-up without leaving the Doctors page (Priority: P1) 🎯 MVP

**Goal**: An "Add a new doctor" button at the top right of the Doctors page opens a pop-up: a fields
step (first name, last name, email, date of birth, specialty, address) followed by a confirm step
showing everything entered, which the Clinic Admin must explicitly confirm before the doctor is
actually created (research.md #3, #4). Success/failure feedback reuses the existing toast mechanism
(Feature 004). The now-fully-superseded full-page add-doctor form and its `/doctors/new` route are
removed (research.md #5).

**Independent Test**: Log in as a Clinic Admin, open the Doctors page, click "Add a new doctor," go
through fields → confirm → Confirm, and verify the new doctor appears in the table with a success
toast, all without a full-page navigation — quickstart.md Scenario 2.

### Tests for User Story 2

> **NOTE: Write these tests FIRST, ensure they FAIL before implementation**

- [X] T004 [P] [US2] Create `modules/appointment-scheduler-web-ui/src/app/onboarding/doctor-onboarding/add-doctor-dialog/add-doctor-dialog.component.spec.ts` covering: submitting the fields step with a missing/invalid field stays on that step and surfaces the error; submitting a complete valid set of fields moves to the confirm step showing exactly those values, with `DoctorOnboardingService.onboardDoctor` NOT yet called; clicking "Back" from the confirm step returns to the fields step with every previously entered value still present; clicking "Cancel" (at either step) calls `MatDialogRef.close()` with no result and no service call; clicking "Confirm" calls `onboardDoctor`, and on success calls `NotificationService.success(...)` naming the doctor and calls `MatDialogRef.close(doctor)`; on failure calls `NotificationService.error(...)` with the server's message and returns to the fields step with the entered values still intact (FR-009)
- [X] T005 [US2] Create `modules/appointment-scheduler-web-ui/src/app/onboarding/doctor-onboarding/add-doctor-dialog/add-doctor-dialog.component.ts` + `.html`: a `MatDialog`-hosted component with a single reactive form (same field shape as the retired full-page form, reusing `createAddressFormGroup`/`AddressFormComponent`) and a `step` signal (`'fields' | 'confirm'`); fields step renders the form; confirm step renders a typed `summary` view (`form.getRawValue()` with `address` cast to `AddressFormValue`, to satisfy `noPropertyAccessFromIndexSignature`) read-only with Confirm/Back/Cancel actions; only the Confirm action calls `DoctorOnboardingService.onboardDoctor()`, making T004 pass (depends on T004) — verified: 24/24 test files, 66/66 tests pass
- [X] T006 [P] [US2] Update `modules/appointment-scheduler-web-ui/src/app/onboarding/doctor-onboarding/doctor-list.component.spec.ts`: add tests covering — clicking "Add a new doctor" opens `AddDoctorDialogComponent` via `MatDialog.open(...)`; when the dialog's `afterClosed()` emits a doctor, it is appended to the displayed `doctors()` list without re-fetching; when it emits `undefined` (cancelled), the list is unchanged

### Implementation for User Story 2

- [X] T007 [US2] In `doctor-list.component.html`, add an "Add a new doctor" button at the top right of the page (wrapped in a `.header` flex row, `doctor-list.component.scss`); in `doctor-list.component.ts`, inject `MatDialog` and open `AddDoctorDialogComponent` on click, subscribing to `afterClosed()` to append a returned doctor to the `doctors()` signal, making T006 pass (depends on T005, T006) — verified: 24/24 test files, 69/69 tests pass
- [X] T008 [US2] Remove `modules/appointment-scheduler-web-ui/src/app/onboarding/doctor-onboarding/doctor-onboarding-form.component.ts`, `.html`, and `.spec.ts` — superseded by `add-doctor-dialog` (research.md #5); nothing references them once the dialog is wired in (depends on T007)
- [X] T009 [US2] Remove the `doctors/new` route entry (`canMatch: [roleGuard('CLINIC_ADMIN')]`, `loadComponent: DoctorOnboardingFormComponent`) from `modules/appointment-scheduler-web-ui/src/app/app.routes.ts` (depends on T008) — verified: 23/23 test files, 66/66 tests pass after removal
- [X] T010 [US2] Execute `appointment-scheduler-specs/005-doctor-management-modal/quickstart.md` Scenario 2 (all 7 steps) against the running app and confirm every expectation (depends on T009) — verified live by the requester: all steps pass, including the date-of-birth picker after the `DateAdapter` fix (see notes below)

**Checkpoint**: User Stories 1 and 2 both work independently — a Clinic Admin can view doctor
details and add a new doctor entirely from the Doctors page.

---

## Phase 5: User Story 3 - Clinic Admin reaches the Doctors page and sees every doctor's basic info at a glance (Priority: P2)

**Goal**: Confirm the existing "Doctors" nav link and table baseline (FR-001, FR-002 — already
built in Features 001/003) still hold, and close the one real gap: a clear empty state when the
clinic has zero doctors (FR-011), which does not exist in the current `doctor-list.component.html`.

**Independent Test**: Log in as a Clinic Admin with zero doctors onboarded, click "Doctors," and
confirm a clear empty-state message appears instead of an empty table — quickstart.md Scenario 1.

### Tests for User Story 3

> **NOTE: Write this test FIRST, ensure it FAILS before implementation**

- [X] T011 [P] [US3] Update `doctor-list.component.spec.ts`: add a test covering — when `listDoctors` returns an empty array, a clear empty-state message renders instead of an empty/missing table — verified: 23/23 test files, 67/67 tests pass

### Implementation for User Story 3

- [X] T012 [US3] In `doctor-list.component.html`, add an `@if (doctors().length === 0)` empty-state message (mirroring `system-admin-home.component.html`'s existing empty-state treatment for zero clinics), making T011 pass (depends on T011). No change is needed for FR-001 (the "Doctors" nav link, Feature 003) or FR-002 (first/last name columns) — both already exist. Note: this markup was already added alongside T007's header/button restructuring of `doctor-list.component.html`; T011 is the test that confirms it.
- [X] T013 [US3] Execute `appointment-scheduler-specs/005-doctor-management-modal/quickstart.md` Scenario 1 (both steps) against the running app and confirm every expectation (depends on T012) — verified live by the requester: all steps pass

**Checkpoint**: All three user stories now work independently — the Doctors page is fully
self-contained for viewing, detailing, and adding doctors.

---

## Phase 6: Polish & Cross-Cutting Concerns

**Purpose**: Final regression pass across all three stories together.

- [X] T014 Run the full frontend test suite (`ng test` in `modules/appointment-scheduler-web-ui`) and confirm everything passes together, including every new/updated spec from US1–US3 — verified: 23/23 test files, 67/67 tests pass; `ng build` also confirmed clean
- [X] T015 [P] Run `npm run stylelint` in `modules/appointment-scheduler-web-ui` and confirm the new dialog and expanded-row markup introduce zero hardcoded colors (Feature 002's drift guard still holds) — the new markup introduced none, but this run surfaced 6 pre-existing violations from Feature 004's toast CSS (raw hex colors never checked against this rule at the time); fixed by extending `styles.scss` with custom `--app-sys-success`/`-success-container`/`-on-success-container` tokens (Material 3 has no built-in success role) and switching the failure toast to Material's own `--mat-sys-error`/`-error-container`/`-on-error-container` tokens — verified: `npm run stylelint` now reports zero violations, and the full test suite + `ng build` still pass after the change
- [X] T016 Execute `appointment-scheduler-specs/005-doctor-management-modal/quickstart.md`'s "Cross-cutting checks" section (no dead `/doctors/new` route, theme conformance, toast styling consistency with Feature 004) as a final combined regression pass across all three stories — verified live by the requester: all scenarios and cross-cutting checks pass. Fixed during this live pass: `MatDialog`-opened `AddDoctorDialogComponent` threw `NG0201: No provider found for DateAdapter` when opening the date-of-birth picker — `MatDialog`-created components don't reliably inherit providers from a plain `MatNativeDateModule` import in a standalone component's `imports` array (the datepicker's calendar overlay is portal-attached outside the normal component tree, unlike a routed page). Fixed by replacing the `MatNativeDateModule` import with an explicit `providers: [provideNativeDateAdapter()]` on `add-doctor-dialog.component.ts`.

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)** and **Foundational (Phase 2)**: No tasks — see notes above.
- **User Story 1 (Phase 3)**: No dependency on Setup/Foundational content (there is none) and no
  dependency on User Stories 2–3's content.
- **User Story 2 (Phase 4)**: No content dependency on User Story 1. Its `add-doctor-dialog.*` files
  (T004, T005) are fully independent/new files. Its `doctor-list.component.*` edits (T006, T007) touch
  the same files T001/T002 already modified, so must be sequenced after them (file-based, not a
  business dependency).
- **User Story 3 (Phase 5)**: No content dependency on User Stories 1–2. Its `doctor-list.component.*`
  edits (T011, T012) touch the same files again, so must be sequenced after Phase 4's edits
  (file-based sequencing).
- **Polish (Phase 6)**: Depends on all three user stories being complete.

### User Story Dependencies

- **User Story 1 (P1)**: No dependency on User Stories 2–3.
- **User Story 2 (P1)**: No dependency on User Story 1's content, only file-sequencing on
  `doctor-list.component.*` as noted above.
- **User Story 3 (P2)**: No dependency on User Stories 1–2's content, only file-sequencing.

### Parallel Opportunities

- T001 (US1 test) and T004 (US2 dialog test) touch different files and can be written in parallel.
- T004 and T005 (the whole `add-doctor-dialog` component) can be developed independently of
  `doctor-list.component.*` work and merged in afterward.
- T015 (stylelint) can run in parallel with T014/T016.
- Because User Stories 1–3 all converge on `doctor-list.component.ts/.html/.spec.ts`, a single
  developer should implement them in priority order (US1 → US2 → US3) sequentially rather than in
  parallel branches, to avoid merge conflicts on those three files; only the new
  `add-doctor-dialog.*` files (US2) are truly parallelizable against the rest.

---

## Parallel Example: User Stories 1 and 2 (independent files)

```bash
# These can start together — different files, no shared dependency:
Task: "Update doctor-list.component.spec.ts with row expand/collapse tests (US1)"
Task: "Create add-doctor-dialog.component.spec.ts with fields/confirm/create tests (US2)"
```

---

## Implementation Strategy

### MVP First (User Stories 1 and 2 — both P1)

1. Complete Phase 3: User Story 1 (T001–T003)
2. Complete Phase 4: User Story 2 (T004–T010)
3. **STOP and VALIDATE**: The Doctors page now supports viewing full detail and adding a doctor
   end-to-end — quickstart.md Scenarios 2 and 3 both pass
4. User Story 3's empty-state gap (Phase 5) can follow as a fast-follow; it doesn't block the MVP

### Incremental Delivery

1. Add User Story 1 → test independently → doctors' full details are viewable (quickstart Scenario 3)
2. Add User Story 2 → test independently → adding a doctor works end-to-end via the pop-up
   (quickstart Scenario 2) — MVP complete (both P1 stories done)
3. Add User Story 3 → test independently → the empty-clinic case is handled cleanly
   (quickstart Scenario 1)
4. Polish → one final combined regression pass across all three

## Notes

- [P] tasks = different files, no dependencies
- [Story] label maps task to specific user story for traceability
- Every implementation task is preceded by its own test task per Constitution Principle V — write
  the test, confirm it fails, then implement until it passes
- `doctor-list.component.ts/.html/.spec.ts` are touched by all three user stories; these edits must
  run sequentially regardless of which stories are otherwise being worked in parallel
- Commit after each task or logical group
- Stop at each phase's checkpoint to validate that story independently before starting the next
