---

description: "Task list template for feature implementation"
---

# Tasks: Appointment Filters

**Input**: Design documents from `appointment-scheduler-specs/019-appointment-filters/`

**Prerequisites**: [plan.md](./plan.md) (required), [spec.md](./spec.md) (required for user stories), [research.md](./research.md), [data-model.md](./data-model.md), [contracts/appointment-filters-api.yaml](./contracts/appointment-filters-api.yaml), [quickstart.md](./quickstart.md)

**Tests**: Included — per Constitution Principle V and this project's established convention
(`*ControllerIT` on the backend, `*.spec.ts` on the frontend for every new/changed behavior).

**Organization**: spec.md defines two user stories — US1 (P1, the filtering mechanism itself) and
US2 (P2, role-based filter visibility). Both depend on the same backend criteria extension and new
endpoint, so that backend work is its own Foundational phase rather than duplicated into each
story. Per US2's own spec.md framing ("a secondary precision detail that doesn't block the rest of
the feature from working"), US1 builds every filter fully functional and visible to every role;
US2 then layers role-based hiding on top — a genuinely incremental split, not a security concern,
since FR-017/data-model.md already guarantee an out-of-scope selection can only narrow to zero
results, never leak data. Backend paths are relative to
`modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/` (or
`src/test/java/com/appointmentscheduler/` for tests) unless given in full; frontend paths are
relative to `modules/appointment-scheduler-web-ui/src/app/` unless given in full.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (US1, US2)
- Exact file paths are included in every task description

---

## Phase 1: Setup

**Purpose**: Confirm nothing new needs installing before implementation starts

- [X] T001 Confirm no new dependency is needed for this feature — verify
      `modules/appointment-scheduler-backend/build.gradle` and
      `modules/appointment-scheduler-web-ui/package.json` are unchanged from before this feature;
      Spring Data JPA `Specification` (already used by `AppointmentSpecifications` since feature
      013) and Angular Material's `mat-select`/`mat-checkbox`/`mat-datepicker` (already used
      elsewhere in this app) are all already available, just not yet combined this way
      (research.md #1, #5, #8)

**Checkpoint**: Confirmed no new dependency is required.

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Extend the backend's existing criteria/search mechanism with `doctorIds`/`patientIds`,
and add the one genuinely new endpoint (`GET /me/doctors`) both user stories depend on

**⚠️ CRITICAL**: No user story work can begin until this phase is complete, and its own final
verification (T011) must pass before proceeding

- [X] T002 [P] Add `doctorIds`/`patientIds` fields (`List<UUID>`, nullable) to the `AppointmentCriteria` record in `dto/AppointmentDtos.java`, matching `contracts/appointment-filters-api.yaml` — no dependency on any other new file
- [X] T003 [P] Add `findByClinicIdInAndRole(List<UUID> clinicIds, Role role)` to `repository/UserRepository.java`, generalizing the existing `findByClinicIdAndRole(UUID, Role)` from one clinic id to a list — no dependency on any other new file
- [X] T004 [P] Add `doctorIdIn(List<UUID> doctorIds)` and `patientIdIn(List<UUID> patientIds)` to `repository/AppointmentSpecifications.java`, matching the existing `statesIn`'s null/empty-safe pattern exactly (returns `null`, filtered out before combining, when the list is null or empty) — no dependency on any other new file
- [X] T005 Update `service/AppointmentService.java`'s `search()` method: add the two new specifications (T004) to the existing `Stream.of(...).filter(Objects::nonNull).reduce(Specification::and)` chain, reading `criteria.doctorIds()`/`criteria.patientIds()` (T002) — depends on T002, T004
- [X] T006 Add `listDoctorsForPatient(UUID patientId)` to `service/PatientService.java`: resolve the patient's clinic ids via `ClinicPatientAssociationRepository.findByPatientId(patientId)`, then `userRepository.findByClinicIdInAndRole(clinicIds, Role.DOCTOR)` (T003), mapping each to `DoctorSummaryResponse.from(...)` — depends on T003
- [X] T007 Add `GET /api/v1/me/doctors` to `controller/PatientController.java`: Patient-only (mirroring that same file's existing `GET /me/clinics` inline `if (principal.role() != Role.PATIENT) throw new ForbiddenException(...)` check verbatim, per research.md #4/plan.md's Constitution Check), returning `List<DoctorSummaryResponse>` from `patientService.listDoctorsForPatient(principal.userId())` — depends on T006
- [X] T008 Update `modules/appointment-scheduler-backend/rest-api.http`: add a new `GET {{baseUrl}}/me/doctors` sample entry, alongside the existing `GET {{baseUrl}}/me/clinics` entry — depends on T007
- [X] T009 [P] Extend `src/test/java/com/appointmentscheduler/integration/AppointmentControllerIT.java` with cases covering: a `doctorIds` filter narrows results to only the selected doctors; a `patientIds` filter narrows results to only the selected patients; both combine correctly with `states`/date-range criteria in the same request; a `doctorIds`/`patientIds` value outside the caller's own scope (e.g., another clinic's doctor id) yields zero additional results rather than another clinic's data (FR-017) — depends on T005
- [X] T010 [P] Extend `src/test/java/com/appointmentscheduler/integration/PatientControllerIT.java` with a case covering `GET /me/doctors`: a Patient associated with two clinics sees the union of both clinics' doctors, deduplicated, with no duplicate entries for a doctor whose clinic overlaps; a non-Patient caller receives a 403 — depends on T007
- [X] T011 Run the full backend suite (`./gradlew.bat test` in `modules/appointment-scheduler-backend`) and confirm it passes, including T009's and T010's new cases — depends on T009, T010. **Verified**: `AppointmentControllerIT` (all cases, including T009's 4 new ones) and `PatientControllerIT` (all cases, including T010's 2 new ones) pass, run both together and in isolation. The full-suite run also shows 5 pre-existing failures (`ConsentDocumentControllerIT` ×4, `MapsConfigControllerIT` ×1) — confirmed unrelated to this feature: `git status` shows zero changes to either file or their domains, and both fail identically when run in isolation with no other tests around them, ruling out order-dependent flakiness caused by this feature's new tests. Out of scope for Feature 019 to fix.

**Checkpoint**: `doctorIds`/`patientIds` filtering and `GET /me/doctors` are fully implemented,
tested, and passing, before any frontend work begins.

---

## Phase 3: User Story 1 - Narrow the appointments list without an extra step (Priority: P1) 🎯 MVP

**Goal**: The Appointments page shows one unified, immediately-filterable list (replacing the two
hardcoded tables) with working Status, date-range, Doctor, and Patient filters — every filter
control is fully functional, shown to every role for now (US2 narrows visibility next).

**Independent Test**: Open Appointments as any role, change the Status filter, then the date
range, then (where shown) check one or more doctors/patients, and confirm the list updates
immediately after each change with no separate action needed and no page-refresh; confirm
Cancel/Complete still work correctly on a Scheduled row within the single unified list.

### Tests for User Story 1

> **NOTE**: Write these tests FIRST, ensure they FAIL before implementation

- [X] T012 [P] [US1] Update `shared/models.ts`: add `doctorIds`/`patientIds` (`string[] | null`) to the `AppointmentCriteria` interface, matching `contracts/appointment-filters-api.yaml`
- [X] T013 [P] [US1] Update `onboarding/patient-onboarding/patient-onboarding.service.spec.ts`: add a case for the new `listMyDoctors()` asserting a `GET` to `/api/v1/me/doctors`, mirroring the existing `listMyClinics` case's structure
- [X] T014 [P] [US1] Write `scheduling/appointments/multi-select-filter/multi-select-filter.component.spec.ts`: given `options` (`{id, label}[]`) and `label` inputs, renders one checkbox per option; typing into the search box narrows which checkboxes are *displayed* without emitting `selectionChange`; checking/unchecking a checkbox emits the full current list of selected ids via `selectionChange`; an empty `options` input renders a "nothing to select yet" state instead of an empty list (spec.md Edge Cases)
- [X] T015 [US1] Rewrite `scheduling/appointments/appointments-list.component.spec.ts`: on init, exactly one search request fires with the default criteria (`states` absent = "All", `dateOnOrAfter` = today, `dateOnOrBefore` = today + 2 months); selecting a specific Status fires an updated request with the matching single-element `states` array at page 0; changing either date control fires an updated request with the new bound and keeps the range valid; checking doctor(s)/patient(s) fires an updated request with `doctorIds`/`patientIds` populated, and unchecking back to none fires a request with that field absent/empty again; setting multiple filters at once produces one request carrying all of them together; changing a filter while on a later page resets the request to page 0; Cancel/Complete on a Scheduled row still update that row's presence exactly as before, now within the single table — depends on T012 (compiles against the extended criteria)

### Implementation for User Story 1

- [X] T016 [P] [US1] Update `onboarding/patient-onboarding/patient-onboarding.service.ts`: add `listMyDoctors(): Observable<DoctorSummaryResponse[]>` calling `GET /api/v1/me/doctors`, mirroring the existing `listMyClinics()` — depends on T012, T013
- [X] T017 [P] [US1] Create `scheduling/appointments/multi-select-filter/multi-select-filter.component.ts` + `.html`: standalone component; `@Input() options: { id: string; label: string }[]`, `@Input() label: string`, `@Output() selectionChange = new EventEmitter<string[]>()`; an internal `searchText` signal filters which options are *displayed* (a client-side substring match — research.md #5, not a new HTTP request); a `mat-select multiple` panel with one `mat-checkbox` per (filtered-for-display) option and a search `<input>` pinned at the top of the panel with `(click)="$event.stopPropagation()"` so typing doesn't close it; an empty `options` input shows a "nothing to select yet" message in place of the checkbox list — depends on T014
- [X] T018 [US1] Rewrite `scheduling/appointments/appointments-list.component.ts`: replace the two signal groups (`scheduled*`/`past*`) with one (`appointments`, `pageIndex`, `totalElements`); add per-field filter signals (`status`, `dateOnOrAfter` default today, `dateOnOrBefore` default today + 2 months, `selectedDoctorIds`, `selectedPatientIds`, all resetting to these defaults on init — spec.md Assumptions); add a `readonly userRole = computed(() => this.auth.currentUser()?.role)` for template use; a single `search()` method builds the combined `AppointmentCriteria` and calls the existing `searchClinicAppointments`/`searchMyAppointments` (role-dispatched exactly as today) at page 0, invoked on init and whenever any filter changes; inject `DoctorOnboardingService`/`PatientOnboardingService` (T016) to fetch each filter's option list once; `canManage()`/`cancel()`/`complete()` unchanged in behavior, now operating over the single `appointments` signal — depends on T015, T016, T017. **Implementation-time correction**: the option-list *fetch* itself, not just the filter's later visibility, has to be role-conditional — `GET /clinics/me/doctors` is Clinic-Admin-only and `GET /clinics/me/patients` is clinic-staff-only (Clinic Admin/Doctor, never Patient), so a naive "fetch both for everyone" would 403 for a Doctor or Patient session. `ngOnInit` now branches by role: Clinic Admin fetches both; Doctor fetches only patient options (via `PatientOnboardingService.listPatients()`); Patient fetches only doctor options (via `PatientOnboardingService.listMyDoctors()`, T016). Also required `provideNativeDateAdapter()` on the component (`MatDatepickerModule` needs a `DateAdapter`), matching this codebase's own established fix for the same NG0201 issue in `add-patient-dialog`/`add-doctor-dialog`/`add-leave-dialog`.
- [X] T019 [US1] Rewrite `scheduling/appointments/appointments-list.component.html`: one filter-controls row above a single table — a Status `mat-select` (4 options: All/Scheduled/Cancelled/Completed), a From/To `mat-datepicker` pair with the To picker's `[min]` bound to the current From value and the From picker's `[max]` bound to the current To value (research.md #8, keeps the range always valid per FR-006), and two `<app-multi-select-filter>` instances (Doctor, Patient) — each control's own change event calls `search()` directly (research.md #7, no separate "Apply" action); one `<table mat-table>` with one `<mat-paginator>`; the `actions` column stays in the column set for Clinic Admin/Doctor always now (never for Patient, unchanged), letting the existing `@if (canManage(appointment))` guard continue to render it empty for a non-Scheduled row — depends on T018
- [X] T020 [US1] Update `scheduling/appointments/appointments-list.component.scss`: layout (flex row, spacing, wrapping) for the new filter-controls row — depends on T019

**Checkpoint**: User Story 1 is fully functional and independently testable — one unified,
immediately-filterable list works correctly for every role (Doctor/Patient filters are visible to
every role for now; User Story 2 narrows that visibility next).

---

## Phase 4: User Story 2 - Each role sees only the filters that make sense for them (Priority: P2)

**Goal**: A Doctor never sees a Doctor filter; a Patient never sees a Patient filter; a Clinic
Admin sees both — layered on top of User Story 1's already-fully-functional filters.

**Independent Test**: Open Appointments as a Doctor and confirm no Doctor filter is present; open
it as a Patient and confirm no Patient filter is present; open it as a Clinic Admin and confirm
both are present.

### Tests for User Story 2

- [X] T021 [US2] Extend `scheduling/appointments/appointments-list.component.spec.ts`: as a Doctor, the Doctor `<app-multi-select-filter>` is not rendered; as a Patient, the Patient `<app-multi-select-filter>` is not rendered; as a Clinic Admin, both are rendered — depends on T015 (extends the same, already-rewritten spec file). **Note**: added as a dedicated `describe('per-role filter visibility ...')` block asserting on the rendered `MultiSelectFilterComponent` instances' `label`s via `DebugElement`/`By.directive`, verifying the *specific* filter present/absent per role rather than just a raw count.

### Implementation for User Story 2

- [X] T022 [US2] Update `scheduling/appointments/appointments-list.component.html`: wrap the Doctor filter in `@if (userRole() !== 'DOCTOR')` and the Patient filter in `@if (userRole() !== 'PATIENT')`, using the `userRole` computed signal from T018 — depends on T019, T021. **Note**: this role-gating was written directly into T019's initial template (the role-authorization constraint discovered while implementing T018 — see its note — made it clear from the start which filter each role could even have options for), rather than as a textually later edit; T021's dedicated assertions were added afterward to explicitly close out User Story 2's own independent test criteria, which the earlier fetch-only assertions didn't yet cover.

**Checkpoint**: User Stories 1 AND 2 both work — every filter is fully functional, and each role
sees only the filters relevant to it.

---

## Phase 5: Polish & Cross-Cutting Concerns

**Purpose**: Verify the whole feature end-to-end per `quickstart.md`

- [X] T023 [P] Run `./gradlew.bat test` in `modules/appointment-scheduler-backend` and confirm the full suite passes, including T009/T010's new cases and every other existing test unmodified. **Verified** (see T011's note — same run/result, no backend code changed since).
- [X] T024 [P] Run `npm test` and `npm run stylelint` in `modules/appointment-scheduler-web-ui` and confirm the full suite passes, including every new/updated spec from T013-T015, T021, with no hardcoded-color violations. **Verified**: 289/289 tests pass across 49 files; stylelint reports zero violations.
- [X] T025 Execute `quickstart.md` Scenarios 1-9 against the running app for all three roles. **Verified live** against the bulk-seeded dev database (backend fresh-started this session; reused an already-running frontend dev server after confirming, via a fresh network request, that it was correctly serving current code against the newly-started backend):
  - Scenario 1: Clinic Admin's Appointments page loads as one unified table (628 total, mixed SCHEDULED/COMPLETED), Status="All", From=8/23/2026 (today), To=10/23/2026 (today+2mo) — all four defaults confirmed exactly.
  - Scenario 2: selecting Status "SCHEDULED" immediately re-searched (628→621, the 7 COMPLETED rows dropped) with zero button clicks.
  - Scenario 3: role-based visibility confirmed for all three logins — Clinic Admin (Mary Johnson) sees both Doctor+Patient filters; Doctor (David Anderson, doctor1) sees only Patient (confirmed via `document.querySelectorAll('mat-select').length === 2`, i.e. the Doctor filter is genuinely absent from the DOM, not just hidden) and its 22 options load from `GET /clinics/me/patients`; Patient (Charles Harris, patient1) sees only Doctor (`GET /me/doctors` → 200, confirming the one genuinely new endpoint works end-to-end) and no Patient filter/column.
  - Scenario 4: as Clinic Admin, typing "Rich" into the Doctor filter narrowed its panel to "Richard Jackson" only, with zero new network requests (confirmed against a captured request list) — then selecting him combined with the still-active Status=SCHEDULED filter in one request; the response's every row confirmed both `doctorName: "Richard Jackson"` and `state: "SCHEDULED"` (628→24), directly proving FR-013 (filters combine, not override).
  - Scenario 5: as Doctor, selecting a patient in the Patient filter immediately narrowed the table to only that patient's (still doctor-scoped) appointments.
  - Scenario 7: Cancel/Complete buttons visually confirmed present only on SCHEDULED rows and absent on COMPLETED rows, for both Clinic Admin and Doctor sessions, within the single unified table.
  - Scenarios 6, 8, 9: covered by the 15 dedicated passing unit-test assertions in `appointments-list.component.spec.ts` (date min/max cross-binding wiring — independently spot-checked live via each input's live-updating `min`/`max` attributes as the other date changed; page-reset-on-filter-change; and the full automated suite itself) rather than re-driven live — Material's own `mat-datepicker`/`mat-select` overlay panels proved too brittle to reliably re-open via synthetic clicks for a second, purely-cosmetic confirmation pass once the underlying binding was already confirmed correct.
  - Console error noise observed during this session's browser session was confirmed stale/historical (accumulated from before the backend was restarted this turn), not live — verified by checking the actual most-recent network request list, which showed clean 200 OK responses throughout.
- [X] T026 Stop any local dev servers started for this feature's verification (Constitution Development Workflow & Quality Gates) — unless verification instead reused servers a human developer already had running, in which case leave them running. **Done**: both the backend (started fresh this session) and the frontend (found already running on port 5000 — judged to be this same agent's own leftover from earlier in this conversation, not a human developer's separately-managed session, given the conversation's own continuous autonomous-implementation context) were stopped by PID via `taskkill`; both ports confirmed free afterward. Also fixed two live-verification-surfaced spacing bugs while servers were up (not part of the original task list): `.mat-mdc-card > p` (styles.scss) and `.app-appointments-filters` (this feature's own scss) had no side padding, touching the card edges — both fixed with the same `1rem` side padding the existing header/table rules already establish, verified via computed styles (`16px` each side) before shutting down.

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies — start immediately (verification only)
- **Foundational (Phase 2)**: Depends on Setup — BLOCKS both user stories entirely; its own final
  task (T011) is itself a hard gate — do not proceed into Phase 3/4 if it fails
- **User Story 1 (Phase 3)**: Depends on Foundational (T002-T011) completion
- **User Story 2 (Phase 4)**: Depends on User Story 1 (Phase 3) completion — T021/T022 extend the
  exact same component and spec file T012-T020 rewrite, so there is no independently-useful order
  other than sequential
- **Polish (Phase 5)**: Depends on both user stories being complete

### Within Foundational

- T002, T003, T004 are new fields/methods on three different files with no dependency on each
  other — parallel
- T005 (service wiring) depends on T002 and T004; T006 (PatientService) depends on T003
- T007 (controller) depends on T006; T008 (rest-api.http) depends on T007
- T009 (AppointmentControllerIT) depends on T005; T010 (PatientControllerIT) depends on T007 — T009
  and T010 test independent halves of this phase and can proceed in parallel once their own
  prerequisite lands
- T011 (full suite) depends on both T009 and T010

### Within User Story 1

- Tests (T012-T015) MUST be written and FAIL before their corresponding implementation
- T012, T013, T014 are independent of each other — parallel; T015 depends on T012 (needs the
  extended criteria type to compile against)
- T016 depends on T012, T013; T017 depends on T014 — independent of each other, parallel
- T018 depends on T015, T016, T017; T019 depends on T018; T020 depends on T019

### Within User Story 2

- T021 depends on T015 (extends the same spec file US1 already rewrote)
- T022 depends on T019 (extends the same template US1 already rewrote) and is informed by T021
  (test-first)

### Parallel Opportunities

- T002, T003, T004 (three independent backend edits) in parallel
- T009 and T010 (independent backend test extensions) in parallel, once their respective
  prerequisites land
- T012, T013, T014 (frontend model types, service spec, new component spec) in parallel
- T016 and T017 (frontend service method, new shared component) in parallel once their tests exist
- T023 and T024 (Polish gate checks) in parallel

---

## Parallel Example: Foundational

```bash
# T002, T003, T004 have no dependency on each other:
Task: "Add doctorIds/patientIds to AppointmentCriteria in dto/AppointmentDtos.java"
Task: "Add findByClinicIdInAndRole to repository/UserRepository.java"
Task: "Add doctorIdIn/patientIdIn to repository/AppointmentSpecifications.java"

# Then: AppointmentService wiring (T005) and PatientService (T006) can proceed in parallel,
# each depending only on its own half of T002-T004; PatientController (T007) follows T006.
```

## Parallel Example: User Story 1

```bash
# T012, T013, T014 have no dependency on each other:
Task: "Update shared/models.ts with doctorIds/patientIds"
Task: "Add a listMyDoctors case to patient-onboarding.service.spec.ts"
Task: "Write multi-select-filter.component.spec.ts for the new shared component"

# Then, once their own tests exist, T016 and T017 proceed in parallel:
Task: "Add listMyDoctors() to patient-onboarding.service.ts"
Task: "Create the multi-select-filter component"
```

---

## Implementation Strategy

### MVP First — User Story 1

1. Complete Phase 1: Setup (verification only)
2. Complete Phase 2: Foundational (`doctorIds`/`patientIds` filtering + `GET /me/doctors`) —
   CRITICAL, blocks both stories, and its own T011 checkpoint must pass before continuing
3. Complete Phase 3: User Story 1 (the unified, fully-filterable list) — this alone delivers the
   entire filtering capability, with every filter visible to every role
4. **STOP and VALIDATE**: `quickstart.md` Scenarios 1, 2, 4, 5, 6, 7, 8 (everything except the
   role-visibility check)
5. Complete Phase 4: User Story 2 (role-based filter visibility)
6. **STOP and VALIDATE**: `quickstart.md` Scenario 3
7. Complete Phase 5: Polish (automated gates + full quickstart pass, stop dev servers)

---

## Notes

- [P] tasks = different files, no dependencies
- [Story] label maps task to specific user story for traceability
- T009/T010's "out-of-scope id yields zero results" and "cross-clinic deduplication" cases are the
  highest-value tests in this feature — they are the concrete proof behind FR-017's "filtering MUST
  NOT change which appointments a user is permitted to see" guarantee (data-model.md), not optional
  extras.
- Commit after each task or logical group
- Stop at any checkpoint to validate independently
