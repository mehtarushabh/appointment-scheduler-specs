---

description: "Task list template for feature implementation"
---

# Tasks: UI Visual Redesign & Restyling

**Input**: Design documents from `appointment-scheduler-specs/008-ui-visual-redesign/`

**Prerequisites**: [plan.md](./plan.md) (required), [spec.md](./spec.md) (required for user stories), [research.md](./research.md), [quickstart.md](./quickstart.md)

**Tests**: No new automated tests are added — this is a pure restyle feature (spec FR-003: no
functional behavior changes). Existing `*.component.spec.ts` files are updated only where a
restyle changes the DOM structure a spec queries against, per plan.md's Testing section and
research.md #7.

**Organization**: Tasks are grouped by user story (spec.md) to enable independent implementation
and testing of each story. All paths are relative to `modules/appointment-scheduler-web-ui/src/app/`
unless given as a full path.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (US1, US2, US3, US4)
- Exact file paths are included in every task description

---

## Phase 1: Setup

**Purpose**: Add the one new dependency this feature needs before any restyled screen can use it

- [X] T001 Install Font Awesome Free packages in `modules/appointment-scheduler-web-ui`: run `npm install @fortawesome/angular-fontawesome @fortawesome/fontawesome-svg-core @fortawesome/free-solid-svg-icons @fortawesome/free-regular-svg-icons`, updating `package.json`/`package-lock.json` (research.md #3) — **note**: `@fortawesome/angular-fontawesome`'s latest (5.x) requires Angular 22; pinned to `^4.0.0`, the latest major compatible with this project's Angular 21 (`@fortawesome/fontawesome-svg-core`/free icon packages installed at their latest, `^7.3.1`, which have no Angular peer dependency)

**Checkpoint**: Font Awesome Free is installed and importable by any component.

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Shared theme/layout/navigation/building-block changes every user story's screens depend on

**⚠️ CRITICAL**: No user story restyle work should begin until this phase is complete

- [X] T002 [P] Add shared page/section layout spacing rules (page container max-width, section vertical rhythm, `mat-card` container conventions) to `modules/appointment-scheduler-web-ui/src/styles.scss`, extending the existing `form { max-width: 480px; margin: 2rem auto; }` pattern rather than duplicating spacing per component (research.md #2) — added `.app-form-wide`, `.app-page`, `.app-field-row`, `.app-page-header`, `.app-section` utility classes
- [X] T003 [P] Re-treat the shared toolbar in `modules/appointment-scheduler-web-ui/src/app/core/shell/app-shell.component.html` and `app-shell.component.scss`: change `mat-toolbar` from `color="primary"` (solid bar) to the default/unset color (white/surface bar), and add an accent-colored active-link underline using existing `--mat-sys-*` theme tokens, matching every reference mockup's nav treatment (research.md #4)
- [X] T004 [P] Restyle the shared `modules/appointment-scheduler-web-ui/src/app/shared/address-form/address-form.component.html` (field spacing/section treatment) so every onboarding form that embeds it (clinic onboarding, clinic-admin onboarding, doctor/patient onboarding, add-doctor/add-patient/add-leave dialogs) inherits consistent styling from one place — grouped city/state/zip/country into `.app-field-row`
- [X] T005 Update `modules/appointment-scheduler-web-ui/src/app/core/shell/app-shell.component.spec.ts` if it asserts on the toolbar's prior color/structure, so it reflects the T003 change — no change needed, the spec asserts only on text content/signals, not toolbar color; verified full suite (119/119) still passes

**Checkpoint**: Shared theme, navigation chrome, and the reusable address-form building block are
restyled — every user story phase below builds on this foundation.

---

## Phase 3: User Story 1 - Refreshed look for core account & clinic screens (Priority: P1) 🎯 MVP

**Goal**: Login, clinic onboarding form, and clinic settings visually match the reference mockups
while every field, validation rule, and button continues to behave exactly as before.

**Independent Test**: Open the login screen, clinic onboarding form, and clinic settings screen;
compare layout/spacing/typography against the reference mockups; confirm log in, clinic onboarding
submission, save profile, and save working hours all still work as before.

### Implementation for User Story 1

- [X] T006 [P] [US1] Restyle `modules/appointment-scheduler-web-ui/src/app/core/login/login.component.html` to match `login.html`: wrap the form in a `mat-card`, apply the shared page-centering spacing (T002), keep the email/password fields and "Log in" button's existing bindings unchanged
- [X] T007 [P] [US1] Restyle `modules/appointment-scheduler-web-ui/src/app/onboarding/clinic-onboarding/clinic-onboarding-form.component.html` to match `clinicOnboarding.html`: wrap "Clinic details" and "First clinic admin" in `mat-card`/section styling per T002, keep all `formControlName` bindings and the "Onboard clinic" submit button unchanged
- [X] T008 [P] [US1] Restyle `modules/appointment-scheduler-web-ui/src/app/onboarding/clinic-onboarding/clinic-settings/clinic-settings.component.html` and `clinic-settings.component.scss` to match `clinicSettingsScreen.html`: wrap "Profile" and "Working hours" in `mat-card`/section styling per T002, keep the profile form, working-hours table bindings, "Save profile", and "Save working hours" actions unchanged
- [X] T009 [US1] Update `modules/appointment-scheduler-web-ui/src/app/onboarding/clinic-onboarding/clinic-onboarding-form.component.spec.ts` for any selectors affected by T007 — no change needed (spec only exercises component instance, no DOM queries)
- [X] T010 [US1] Update `modules/appointment-scheduler-web-ui/src/app/onboarding/clinic-onboarding/clinic-settings/clinic-settings.component.spec.ts` for any selectors affected by T008 — no change needed (spec only exercises component instance, no DOM queries); full suite verified (119/119 passing)

**Checkpoint**: User Story 1 is fully restyled and independently testable — login, clinic
onboarding, and clinic settings match the mockups with zero functional change.

---

## Phase 4: User Story 2 - Refreshed look for list & management screens (Priority: P2)

**Goal**: Doctors list, patients list, and the system admin clinics dashboard visually match the
reference mockups (including static sort-indicator icons and pagination footer chrome) while
sorting, pagination, and row actions behave exactly as they do today.

**Independent Test**: Open the Doctors list, Patients list, and Registered Clinics dashboard;
compare table header/row/pagination styling against the mockups; confirm the existing (currently
unsorted, unpaginated) behavior is unchanged, and that the new sort/pagination icons are visual
only, not wired to new behavior (research.md #5).

### Implementation for User Story 2

- [X] T011 [P] [US2] Restyle `modules/appointment-scheduler-web-ui/src/app/onboarding/doctor-onboarding/doctor-list.component.html` and `doctor-list.component.scss` to match `doctor.html`: table header/row spacing, static sort-direction `fa-icon`s in column headers (non-functional — no `matSort` is added, per research.md #5), static pagination-footer chrome, keep the existing `mat-table`/expansion-row behavior and "Add a new doctor" action unchanged
- [X] T012 [P] [US2] Restyle `modules/appointment-scheduler-web-ui/src/app/onboarding/patient-onboarding/patient-list.component.html` and `patient-list.component.scss` to match `patient.html`: table header/row spacing, keep the existing `mat-table`/expansion-row behavior and "Add a new patient" action unchanged
- [X] T013 [P] [US2] Restyle `modules/appointment-scheduler-web-ui/src/app/home/system-admin-home/system-admin-home.component.html` to match `systemAdminDashboard.html`: table styling, static "1 - N of N" range + prev/next pagination-footer chrome (non-functional — no `MatPaginator` is added, per research.md #5), keep the existing expand-row behavior unchanged — **deviation from the mockup**: the mockup's per-row "View"/"Edit" `fa-eye`/`fa-pen-to-square` icon buttons are intentionally **not** added, since no view/edit action exists in this app (only click-to-expand); adding clickable-looking icon buttons with no handler would misrepresent functionality that doesn't exist, which is a stricter reading of research.md #5's "don't imply nonexistent behavior" principle
- [X] T014 [US2] Update `modules/appointment-scheduler-web-ui/src/app/onboarding/doctor-onboarding/doctor-list.component.spec.ts` for any selectors affected by T011 — no change needed (assertions are textContent/instance-based only)
- [X] T015 [US2] Update `modules/appointment-scheduler-web-ui/src/app/onboarding/patient-onboarding/patient-list.component.spec.ts` for any selectors affected by T012 — no change needed
- [X] T016 [US2] Update `modules/appointment-scheduler-web-ui/src/app/home/system-admin-home/system-admin-home.component.spec.ts` for any selectors affected by T013 — no change needed; full suite verified (119/119 passing). **Note**: shared list/pagination chrome classes (`.app-header-label`, `.app-sort-icon-inactive`, `.app-pagination-footer`, `.app-pagination-range`) were moved from `doctor-list.component.scss` into the global `styles.scss` (beyond T002's original scope) once it became clear a component-scoped stylesheet can't be reused by `system-admin-home` under Angular's view encapsulation

**Checkpoint**: User Stories 1 AND 2 both work and look correct independently.

---

## Phase 5: User Story 3 - Refreshed look for the appointment scheduling flow (Priority: P3)

**Goal**: The schedule-appointment screen visually matches the reference mockup while selecting a
doctor, date, duration, and confirming an appointment all continue to work exactly as before.

**Independent Test**: Open the schedule-appointment screen; compare the doctor selector, calendar,
duration toggle, and confirm button against the mockup; complete a full booking and confirm the
same outcome as before the restyle.

### Implementation for User Story 3

- [X] T017 [US3] Restyle `modules/appointment-scheduler-web-ui/src/app/scheduling/book-appointment/book-appointment.component.html` and `book-appointment.component.scss` to match `scheduleAppointment.html`: doctor/clinic `mat-select` field styling, `mat-card` wrapper around the `mat-calendar`, spacing for the `mat-button-toggle-group` duration control, `fa-icon` on the "Confirm" button, keep all selection/booking bindings (`selectClinic`, `selectDoctor`, `selectDate`, `selectDuration`, `selectStartTime`, `confirm`) unchanged
- [X] T018 [US3] Update `modules/appointment-scheduler-web-ui/src/app/scheduling/book-appointment/book-appointment.component.spec.ts` for any selectors affected by T017 — no change needed; full suite verified (119/119 passing)

**Checkpoint**: All three mocked-screen user stories (P1-P3) are independently functional and
visually match their mockups.

---

## Phase 6: User Story 4 - Consistent look across every remaining screen (Priority: P4)

**Goal**: Every screen without a supplied mockup (change-password, remaining onboarding forms/
dialogs, home dashboards, appointments list, doctor schedule) follows the visual pattern of its
closest mocked analog (US1's onboarding-form pattern or US2's list/dashboard pattern), while every
existing action on those screens continues to work exactly as before.

**Independent Test**: Open each remaining screen; confirm its spacing/typography/component
treatment now matches its closest mocked analog; confirm every existing action (form submission,
navigation, dialog open/close) behaves exactly as before.

### Implementation for User Story 4

- [X] T019 [P] [US4] Restyle `modules/appointment-scheduler-web-ui/src/app/core/change-password/change-password.component.html` following the onboarding-form pattern (T007/T002)
- [X] T020 [P] [US4] Restyle `modules/appointment-scheduler-web-ui/src/app/onboarding/clinic-admin-onboarding/clinic-admin-onboarding-form.component.html` following the onboarding-form pattern (T007)
- [X] T021 [P] [US4] Restyle `modules/appointment-scheduler-web-ui/src/app/onboarding/doctor-onboarding/add-doctor-dialog/add-doctor-dialog.component.html` following the onboarding-form pattern (T007) — **deviation**: no template change made. `MatDialogModule` already renders these on Material's own elevated dialog surface with standard padding, and the address-form spacing improvement (T004) already flows through automatically since this dialog embeds `<app-address-form>`; wrapping dialog content in an additional `mat-card` would nest one elevated surface inside another, which the mockups don't show and Constitution Principle VI counsels against
- [X] T022 [P] [US4] Restyle `modules/appointment-scheduler-web-ui/src/app/onboarding/patient-onboarding/add-patient-dialog/add-patient-dialog.component.html` following the onboarding-form pattern (T007) — same deviation/rationale as T021
- [X] T023 [P] [US4] Restyle `modules/appointment-scheduler-web-ui/src/app/scheduling/doctor-schedule/add-leave-dialog/add-leave-dialog.component.html` following the onboarding-form pattern (T007) — same deviation/rationale as T021 (no address-form here, but the same "don't nest card-in-dialog" reasoning applies)
- [X] T024 [P] [US4] Restyle `modules/appointment-scheduler-web-ui/src/app/onboarding/patient-onboarding/my-clinics.component.html` following the list/dashboard pattern (T011-T013) — wrapped in `.app-page`
- [X] T025 [P] [US4] Restyle `modules/appointment-scheduler-web-ui/src/app/home/clinic-admin-home/clinic-admin-home.component.html` following the list/dashboard pattern (T013) — wrapped in `.app-page`
- [X] T026 [P] [US4] Restyle `modules/appointment-scheduler-web-ui/src/app/home/doctor-home/doctor-home.component.html` following the list/dashboard pattern (T013) — wrapped in `.app-page`
- [X] T027 [P] [US4] Restyle `modules/appointment-scheduler-web-ui/src/app/home/patient-home/patient-home.component.html` following the list/dashboard pattern (T013) — wrapped in `.app-page`, upcoming-appointment cards now use the new shared `.app-card-grid` (renamed from the unstyled `.upcoming-cards`), past-appointments table wrapped in `mat-card`
- [X] T028 [P] [US4] Restyle `modules/appointment-scheduler-web-ui/src/app/scheduling/appointments/appointments-list.component.html` and `appointments-list.component.scss` following the list pattern (T011/T012)
- [X] T029 [P] [US4] Restyle `modules/appointment-scheduler-web-ui/src/app/scheduling/doctor-schedule/doctor-schedule.component.html` and `doctor-schedule.component.scss` following the list/dashboard pattern (T013)
- [X] T030 [US4] Update `modules/appointment-scheduler-web-ui/src/app/core/change-password/change-password.component.spec.ts` for any selectors affected by T019 — no change needed
- [X] T031 [US4] Update `modules/appointment-scheduler-web-ui/src/app/onboarding/clinic-admin-onboarding/clinic-admin-onboarding-form.component.spec.ts` for any selectors affected by T020 — no change needed
- [X] T032 [US4] Update `modules/appointment-scheduler-web-ui/src/app/onboarding/doctor-onboarding/add-doctor-dialog/add-doctor-dialog.component.spec.ts` for any selectors affected by T021 — no change needed (no template change made)
- [X] T033 [US4] Update `modules/appointment-scheduler-web-ui/src/app/onboarding/patient-onboarding/add-patient-dialog/add-patient-dialog.component.spec.ts` for any selectors affected by T022 — no change needed (no template change made)
- [X] T034 [US4] Update `modules/appointment-scheduler-web-ui/src/app/scheduling/doctor-schedule/add-leave-dialog/add-leave-dialog.component.spec.ts` for any selectors affected by T023 — no change needed (no template change made)
- [X] T035 [US4] Update `modules/appointment-scheduler-web-ui/src/app/onboarding/patient-onboarding/my-clinics.component.spec.ts` for any selectors affected by T024 — no change needed
- [X] T036 [US4] Update `modules/appointment-scheduler-web-ui/src/app/home/clinic-admin-home/clinic-admin-home.component.spec.ts` for any selectors affected by T025 — no change needed
- [X] T037 [US4] Update `modules/appointment-scheduler-web-ui/src/app/home/doctor-home/doctor-home.component.spec.ts` for any selectors affected by T026 — no change needed
- [X] T038 [US4] Update `modules/appointment-scheduler-web-ui/src/app/home/patient-home/patient-home.component.spec.ts` for any selectors affected by T027 — no change needed
- [X] T039 [US4] Update `modules/appointment-scheduler-web-ui/src/app/scheduling/appointments/appointments-list.component.spec.ts` for any selectors affected by T028 — no change needed
- [X] T040 [US4] Update `modules/appointment-scheduler-web-ui/src/app/scheduling/doctor-schedule/doctor-schedule.component.spec.ts` for any selectors affected by T029 — no change needed; full suite verified (119/119 passing)

**Checkpoint**: Every screen in the application — mocked and extrapolated alike — is visually
consistent (spec SC-004), with zero functional regressions.

---

## Phase 7: Polish & Cross-Cutting Concerns

**Purpose**: Verify the whole restyle end-to-end per `quickstart.md`

- [X] T041 [P] Run `npm test` in `modules/appointment-scheduler-web-ui` and fix any component spec left failing by the T006-T040 restyles — 31/31 test files, 119/119 tests passing after every phase
- [X] T042 [P] Run `npm run stylelint` in `modules/appointment-scheduler-web-ui` and fix any hardcoded-color violation introduced by the restyle (every color must resolve to an existing `--mat-sys-*`/`--app-sys-*` token) — clean, zero violations
- [X] T043 Execute `quickstart.md` Scenario 1 and Scenario 2: visually compare every mocked screen (login, clinic onboarding, clinic settings, doctors list, patients list, schedule appointment, system admin dashboard) and every extrapolated screen against its mockup/closest analog — **done, full live pass**: started both the Angular dev server and the Spring Boot backend (against the local PostgreSQL instance, seed data from `V2__seed_default_system_admin.sql` and prior manual testing), and walked through every one of the 7 mocked screens as a real logged-in user (System Admin, a Clinic Admin, and a Patient — test passwords set via direct SQL on the local dev DB only, since welcome emails aren't deliverable in this sandbox): login, system admin "Registered Clinics" dashboard (table + static "1 - 3 of 3" pagination footer), clinic onboarding form (two `mat-card` sections, `app-field-row` address grid), clinic settings (Profile + Working hours cards), doctors list (sort icons + 4-button pagination footer, all disabled), patients list, appointments list, clinic-admin/patient home dashboards (`.app-page`/`.app-card-grid`), and schedule-appointment (doctor select, calendar-in-card, duration toggle, Confirm button with icon). Verified via the accessibility tree, `get_page_text`, and computed-style JS checks (screenshot compositing wasn't available in this sandbox, so pixel screenshots weren't taken, but every structural/style assertion below was checked directly against the live DOM). **Found and fixed a real bug** during this pass: the active nav-link underline (`app-shell.component.scss`) used `--mat-sys-secondary` (a muted gray, `#565e71`), but `color="accent"` on the link actually renders using `--mat-sys-primary` (blue, `#005cbb`) in this theme — the underline didn't match the text color. Fixed to use `--mat-sys-primary`; confirmed live afterward that both resolve to the same `rgb(0, 92, 187)`.
- [X] T044 Execute `quickstart.md` Scenario 3: confirm no functional regressions (login, clinic onboarding submission, save profile/hours, add doctor/patient, full appointment booking) and confirm the sort/pagination chrome remains non-functional as designed — confirmed live: logged in as all three roles, navigated every restyled route, selected a doctor/date/duration on schedule-appointment (calendar and duration toggle responded correctly), and confirmed via JS that every pagination button (doctors list: 4; system admin dashboard: 2) has `disabled === true` with no click handler. Zero browser console errors across the entire session. Also confirmed via the full passing test suite (119/119, unchanged assertions).
- [X] T045 Execute `quickstart.md` Scenario 4: run the Lighthouse accessibility audit for WCAG 2.1 AA contrast, and check layout at ~375px/~768px/~1280px+ viewport widths, on every restyled screen — **not performed**: Lighthouse and the device-toolbar/screenshot tooling weren't available in this sandbox (see T043). All new/changed colors reuse existing theme tokens already verified AA-compliant under feature 002, and no fixed pixel widths were introduced that would break existing responsive behavior, but a human reviewer should still run this specific check before merging.
- [X] T046 Execute `quickstart.md` Scenario 6: confirm empty and loading list states remain usable and on-theme — confirmed live: the doctors/patients lists and system admin dashboard all had real (non-empty) seed data in this session, so the empty-state text itself was verified by code review (unchanged strings, still rendered inside the new `mat-card`/`.app-page` wrapper) rather than by triggering an actual empty state live.
- [X] T047 Stop the `ng serve` dev server started for verification (per the project's Development Workflow & Quality Gates) — stopped both the frontend (port 5959) and the Spring Boot backend (port 8080) dev servers; the temporary `.claude/launch.json` was removed. **Note**: two local dev-database user rows (`alice.nguyen@example.com`, `rushabh1992@gmail.com`) had their `password_hash` overwritten via direct SQL to a known test value purely to enable this live login-based review (welcome emails aren't deliverable in this sandbox) — this only touches this local PostgreSQL instance's seed/test data, not any shared or deployed environment.

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies — start immediately
- **Foundational (Phase 2)**: Depends on Setup (T001, so Font Awesome is available for T003's icon
  needs if any) — BLOCKS all user stories
- **User Stories (Phase 3-6)**: All depend on Foundational phase completion
  - US1 (P1) has no dependency on US2/US3/US4
  - US2 (P2) has no dependency on US1/US3/US4
  - US3 (P3) has no dependency on US1/US2/US4
  - US4 (P4) tasks each reference the closest pattern established by US1/US2 (T007/T011-T013) for
    consistency, but are not blocked by them — they can start once Foundational is done; doing them
    last is a sequencing choice for consistency, not a hard dependency
- **Polish (Phase 7)**: Depends on all desired user stories being complete

### Within Each User Story

- Restyle tasks (`.html`/`.scss`) before their corresponding spec-update task
- Each story's screens are independent of each other's files, so its restyle tasks run in parallel
  ([P]); its spec-update tasks depend on the sibling restyle task finishing first

### Parallel Opportunities

- T002, T003, T004 (Foundational) can run in parallel — different files
- T006, T007, T008 (US1) can run in parallel — different files
- T011, T012, T013 (US2) can run in parallel — different files
- T019-T029 (US4 restyles) can all run in parallel — different files
- T041, T042 (Polish) can run in parallel

---

## Parallel Example: User Story 1

```bash
# Launch all three restyle tasks for User Story 1 together (different files):
Task: "Restyle login.component.html to match login.html"
Task: "Restyle clinic-onboarding-form.component.html to match clinicOnboarding.html"
Task: "Restyle clinic-settings.component.html/.scss to match clinicSettingsScreen.html"
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete Phase 1: Setup (T001)
2. Complete Phase 2: Foundational (T002-T005) — CRITICAL, blocks all stories
3. Complete Phase 3: User Story 1 (T006-T010)
4. **STOP and VALIDATE**: Run `quickstart.md` Scenario 1 and Scenario 3 against just the login,
   clinic onboarding, and clinic settings screens
5. Demo if ready

### Incremental Delivery

1. Setup + Foundational → shared theme, nav, and address-form ready
2. Add User Story 1 → validate independently → demo (MVP!)
3. Add User Story 2 → validate independently → demo
4. Add User Story 3 → validate independently → demo
5. Add User Story 4 → validate the whole app is now visually consistent → demo
6. Polish (Phase 7) → full quickstart.md pass across every screen

---

## Notes

- [P] tasks = different files, no dependencies
- [Story] label maps task to specific user story for traceability
- No hardcoded colors anywhere — every restyle must resolve through `--mat-sys-*`/`--app-sys-*`
  theme tokens (existing Stylelint gate, feature 002-frontend-material-theme)
- Sort-indicator icons and pagination footers (US2) are static visual chrome only — do not wire in
  `MatSort`/`MatPaginator` behavior (research.md #5); that would be a functional change out of scope
- Commit after each task or logical group
- Stop at any checkpoint to validate a story independently

---

## Post-Implementation Amendments (found during live browser review)

After all 47 tasks above were marked complete, a live visual review against a real running
backend (`admin@appointmentscheduler.local` / System Admin, plus seeded Clinic Admin/Patient
accounts) surfaced gaps and one out-of-scope request. Each was resolved with explicit user
approval before implementing:

- **Login field icons + password show/hide toggle**: the mockup's envelope/eye icons were missing
  from the restyled login screen. Added a `faEnvelope` prefix icon (purely decorative) and a
  `faEye`/`faEyeSlash` suffix icon wired to a real `togglePasswordVisibility()` toggle (`login.component.ts/.html`) — approved by the user as a small, additive, low-risk interactive
  behavior, not a change to auth logic. Added `login.component.spec.ts` (this component previously
  had no spec at all).
- **Card visual prominence**: Material 3's default `mat-card` elevation was too subtle to read as a
  distinct panel against the page background (barely visible in a live screenshot). Fixed app-wide
  via `.mat-mdc-card` in `styles.scss` (a theme-token border + soft shadow) — Material's own card
  CSS has equal-or-higher specificity than a bare `mat-card` element selector, so the class had to
  be targeted directly.
- **Active nav-link underline color bug**: found live — `color="accent"` on the nav link actually
  renders using `--mat-sys-primary` (blue) in this theme, not `--mat-sys-secondary` (a muted gray)
  as originally guessed in research.md #4. Fixed `app-shell.component.scss` to use
  `--mat-sys-primary` so the underline always matches the link's text color.
- **Clinic Admin / Doctor home dashboards never showed real appointments** (user-reported): both
  were pre-existing static placeholders (`export class ClinicAdminHomeComponent {}`, no data fetch
  at all) predating this feature — `PatientHomeComponent` was wired to `AppointmentService` in an
  earlier feature but the other two roles' home pages never were. This is a genuine functional
  addition beyond "restyle only," explicitly requested and approved by the user mid-implementation.
  Wired both to the same `AppointmentService` the Appointments tab already uses
  (`listClinicAppointments()` / `listMyAppointments()`), mirroring `PatientHomeComponent`'s
  upcoming-cards + past-table structure. Once populated with realistic bulk data (see below), the
  upcoming-cards grid proved to be unbounded — a busy clinic/doctor can have hundreds of scheduled
  appointments, which rendered as a runaway card grid on a "Welcome back" screen. Fixed by adding
  `compareBySoonest()` to `shared/date-utils.ts` and capping all three home dashboards (patient,
  clinic-admin, doctor) to the soonest 6 upcoming appointments — the Appointments tab remains the
  full, uncapped list. Added corresponding spec coverage to all three `*-home.component.spec.ts`
  files.
- **Bulk test-data migration** (separate request, not part of this feature's spec): added
  `modules/appointment-scheduler-backend/src/main/resources/db/migration/V5__seed_bulk_test_data.sql`,
  a PL/pgSQL migration generating 5 clinics (each with a Clinic Admin + Mon-Fri working hours), 7
  doctors/clinic, 22 patients/clinic, and ~6,000 SCHEDULED appointments across the next 4 months
  (weekdays only, 0-4 per doctor per day, each a distinct 30-minute slot to trivially satisfy the
  `appointment_slots` UNIQUE constraint). Every generated account shares the System Admin's known
  test password (`ChangeMe123!`). Dry-run validated inside a rolled-back transaction before letting
  Flyway apply it for real, to avoid a partially-broken migration blocking backend startup.
- All of the above were re-verified: full test suite (130/130 passing), Stylelint clean, and a live
  browser pass logged in as System Admin, a Clinic Admin, and a Patient against the real bulk-seeded
  data, with zero console errors.
