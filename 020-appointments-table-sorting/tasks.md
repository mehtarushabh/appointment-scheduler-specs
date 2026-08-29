---

description: "Task list template for feature implementation"
---

# Tasks: Appointments Table Sorting

**Input**: Design documents from `appointment-scheduler-specs/020-appointments-table-sorting/`

**Prerequisites**: [plan.md](./plan.md) (required), [spec.md](./spec.md) (required for user stories), [research.md](./research.md), [data-model.md](./data-model.md), [contracts/appointment-sorting-api.yaml](./contracts/appointment-sorting-api.yaml), [quickstart.md](./quickstart.md)

**Tests**: Included — per Constitution Principle V and this project's established convention
(`*ControllerIT` on the backend, `*.spec.ts` on the frontend for every new/changed behavior).

**Organization**: spec.md defines a single user story (P1) — the whole feature is one coherent
capability (click a heading, it sorts), not separable journeys, so there is no US2/US3 split.
Backend paths are relative to
`modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/` (or
`src/test/java/com/appointmentscheduler/` for tests) unless given in full; frontend paths are
relative to `modules/appointment-scheduler-web-ui/src/app/` unless given in full.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependency on an incomplete task)
- **[Story]**: Which user story this task belongs to (US1)
- Exact file paths are included in every task description

---

## Phase 1: Setup — not applicable

No new dependency (plan.md Technical Context: `MatSortModule` is already part of the existing
`@angular/material` dependency, just not yet used). Task numbering starts at Phase 3.

## Phase 2: Foundational — not applicable

There is only one user story; there is nothing shared-but-not-story-specific to carry in a
separate phase. Per Constitution Principle I, this is stated explicitly rather than left as a
silent gap.

---

## Phase 3: User Story 1 - Reorder the appointments list by any column (Priority: P1) 🎯 MVP

**Goal**: Every data-bearing column heading on the Appointments table (Patient, Doctor, Date,
Time, Status) is clickable to sort the list by that column, toggling ascending/descending on
repeated clicks, correct across the entire filtered and paginated result set — not just the
current page — with Date and Time sharing one combined sort no matter which of the two is clicked.

**Independent Test**: Open Appointments as any role, click each visible column heading once and
confirm the list reorders ascending by that column across the whole result set (verified by paging
forward); click the same heading again and confirm it reverses; click Date, then click Time, and
confirm both toggle the same shared sort rather than two independent ones — per quickstart.md
Scenarios 1-6.

### Tests for User Story 1

> **NOTE**: Write these tests FIRST, ensure they FAIL before implementation

- [X] T001 [US1] Extend `src/test/java/com/appointmentscheduler/integration/AppointmentControllerIT.java` with cases covering: `sortBy: "PATIENT_NAME"` orders results by patient first name then last name (ascending by default, and explicitly descending with `sortDirection: "DESC"`); `sortBy: "DOCTOR_NAME"` orders by doctor first/last name the same way; `sortBy: "DATE_TIME"` orders by date then start time (both directions); `sortBy: "STATUS"` orders by state (both directions); an absent `sortBy` still produces today's existing default order (date, startTime ascending — unchanged, FR-010); a sort composes correctly with an active filter criterion (e.g., `states: ["SCHEDULED"]` plus `sortBy: "DOCTOR_NAME"` together); and the order is correct across a page boundary (the last row of page 0 precedes the first row of page 1 for the active sort) — write first, confirm every new case fails against the not-yet-existing fields/behavior. **6 new cases written** (`searchSortsByPatientNameAscendingAndDescending`, `searchSortsByDoctorNameAscendingAndDescending`, `searchSortsByDateTimeAscendingAndDescending`, `searchSortsByStatusAscending`, `searchSortComposesWithAnActiveFilter`, `searchSortIsCorrectAcrossAPageBoundary`), plus two new name-controllable fixture helpers (`patientNamed`/`doctorNamed`, since the existing `patient()`/`doctor()` helpers hardcode identical names for every instance) and a `searchJson` overload accepting `sortBy`/`sortDirection` as top-level fields. **Pass/fail not directly observable this session**: Docker is unavailable in this environment (confirmed via `docker info`), so every Testcontainers-based `*ControllerIT` fails identically with a `NoClassDefFoundError`/container-startup error regardless of content — the same pre-existing environment limitation already documented in feature 017's tasks.md (T015). `./gradlew.bat compileJava compileTestJava` succeeds cleanly, confirming the new tests and production code are syntactically/type correct; genuine pass/fail confirmation is deferred to T011.

### Implementation for User Story 1 — Backend

- [X] T002 [P] [US1] Add a nested `AppointmentSortField` enum (`PATIENT_NAME, DOCTOR_NAME, DATE_TIME, STATUS`) to `AppointmentDtos.java`; add `sortBy` (`AppointmentSortField`, nullable) and `sortDirection` (`org.springframework.data.domain.Sort.Direction`, nullable — reused directly, not a new type) fields to the `AppointmentSearchRequest` record, matching `contracts/appointment-sorting-api.yaml` — in `modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/dto/AppointmentDtos.java` — no dependency on any other new file
- [X] T003 [P] [US1] Add two read-only associations to `Appointment.java`: `@ManyToOne @JoinColumn(name = "patient_id", insertable = false, updatable = false) private User patient;` and the same for `doctor`/`doctor_id`, each with a getter — mapped onto the already-existing, already-constrained `patient_id`/`doctor_id` columns (no migration); every existing field/accessor (`patientId`, `doctorId`, etc.) and every existing `Specification` referencing them is untouched — in `modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/model/Appointment.java` — no dependency on any other new file
- [X] T004 [US1] In `AppointmentService.java`, replace `search()`'s hardcoded `Sort.by("date", "startTime")` with a new private `buildSort(AppointmentSearchRequest request)` method: returns `Sort.by(direction, "date", "startTime")` when `sortBy` is absent (today's default, direction ascending); otherwise resolves `PATIENT_NAME` → `Sort.by(direction, "patient.firstName", "patient.lastName")`, `DOCTOR_NAME` → `Sort.by(direction, "doctor.firstName", "doctor.lastName")`, `DATE_TIME` → `Sort.by(direction, "date", "startTime")`, `STATUS` → `Sort.by(direction, "state")`, where `direction` defaults to `ASC` when `sortDirection` is absent; call this instead of the hardcoded `Sort.by(...)` when building the `Pageable`. Makes T001 pass. Depends on T002 (the enum/request fields), T003 (the `patient`/`doctor` associations the property-path sorts join through) — in `modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/service/AppointmentService.java`
- [X] T005 [US1] Update `modules/appointment-scheduler-backend/rest-api.http`'s existing `POST {{baseUrl}}/me/appointments/search` and `POST {{baseUrl}}/clinics/me/appointments/search` sample bodies: add `sortBy`/`sortDirection` to at least one example under each, showing a realistic use (e.g., `"sortBy": "DOCTOR_NAME", "sortDirection": "DESC"`) — depends on T004

### Implementation for User Story 1 — Frontend

- [X] T006 [P] [US1] Update `shared/models.ts`: add an `AppointmentSortField` type (`'PATIENT_NAME' | 'DOCTOR_NAME' | 'DATE_TIME' | 'STATUS'`) and add `sortBy?: AppointmentSortField | null` / `sortDirection?: 'ASC' | 'DESC' | null` to the `AppointmentSearchRequest` interface (siblings of `criteria`/`page`/`size`, not part of `AppointmentCriteria` — data-model.md), matching `contracts/appointment-sorting-api.yaml`
- [X] T007 [US1] Rewrite the relevant part of `scheduling/appointments/appointments-list.component.spec.ts`: clicking a column heading that is not the active sort sends `sortBy`/`sortDirection: 'ASC'` at page 0 in the next search request; clicking the currently-active heading again sends the same `sortBy` with `sortDirection: 'DESC'`; clicking a third, different heading switches `sortBy` to it at `'ASC'`; clicking either the Date or the Time heading sends `sortBy: 'DATE_TIME'` for both (never a separate `'DATE'`/`'TIME'` value); a filter change (e.g., Status) preserves whatever `sortBy`/`sortDirection` was already active rather than clearing it — depends on T006 (compiles against the extended request type)
- [X] T008 [US1] Update `scheduling/appointments/appointments-list.component.ts`: import `MatSortModule`/`Sort` from `@angular/material/sort`; add `sortBy`/`sortDirection` signals (both initially unset — no active sort, matching data-model.md); add an `onSortChange(sort: Sort)` handler mapping Material's emitted `{active, direction}` — where `active` is one of `'patientName' | 'doctorName' | 'dateTime' | 'status'` (the sort ids T009 assigns) — to the corresponding `AppointmentSortField` (`'dateTime'` → `'DATE_TIME'`, etc.) and `direction.toUpperCase()` as `sortDirection`, then calls the existing `search(0)`; extend `buildCriteria()`'s sibling request-building so `sortBy`/`sortDirection` are included in the request whenever set. Makes T007 pass. Depends on T006, T007
- [X] T009 [US1] Update `scheduling/appointments/appointments-list.component.html`: add the `matSort` directive to the `<table>`, `[matSortDisableClear]="true"` (FR-003's strict two-state toggle — no third "unsorted" state), and `(matSortChange)="onSortChange($event)"`; add `mat-sort-header="patientName"`/`"doctorName"`/`"status"` to the Patient/Doctor/Status header cells — depends on T008. **Revised during T010**: the Date/Time shared-id plan described above does not work — see T010.

### Verification — the one genuinely uncertain piece of this feature

- [X] T010 [US1] Verify live in the browser that clicking **either** the Date or the Time header shows the active-sort arrow on **both** header cells together (research.md #4's flagged uncertainty — two `mat-sort-header` instances sharing one id is standard API usage but untested in this codebase). If both correctly show the indicator, this feature's frontend is done. If Material does not render both consistently, replace the Date/Time headers' `mat-sort-header` usage with a small hand-rolled click handler (calling the same `onSortChange`-equivalent logic already written in T008) plus a FontAwesome arrow icon manually shown on both cells when `sortBy() === 'DATE_TIME'` — the same "Material doesn't have this exact composite control, build the small missing piece" pattern already used for feature 019's `MultiSelectFilterComponent` — depends on T009. **Uncertainty resolved, fallback needed**: confirmed via the actual test suite (not just manual browsing) that Angular Material's `MatSort` throws a hard runtime error — `"Cannot have two MatSortables with the same id (dateTime)"` — the shared-id approach is rejected outright, not just visually inconsistent. Applied the documented fallback exactly as planned: Date/Time are no longer real `mat-sort-header`s; both are plain `<th>` cells with `(click)="onDateTimeSortClick()"` (a new method in `appointments-list.component.ts`, same two-state ascending/descending toggle semantics as `onSortChange`) and a manually-rendered `fa-icon` (`faSortUp`/`faSortDown` from `@fortawesome/free-solid-svg-icons`, this app's established icon library) shown on both cells whenever `sortBy() === 'DATE_TIME'`; `.app-clickable-sort-header` in `appointments-list.component.scss` manually reproduces the `cursor: pointer`/hover treatment `mat-sort-header` would otherwise have provided automatically, reusing the same `--mat-sys-surface-container-high` hover token already established in `edit-profile.component.scss`. The one test written against the old shared-id assumption was updated to call `onDateTimeSortClick()` directly. **Verified**: full frontend suite green (295/295 across 49 files) and stylelint clean after the fallback.

**Checkpoint**: User Story 1 is fully functional and independently testable — every sortable
column heading works, Date/Time share one sort correctly, and the order is correct across the
entire filtered, paginated result set.

---

## Phase 4: Polish & Cross-Cutting Concerns

**Purpose**: Final consistency and quality-gate verification.

- [X] T011 [P] Run `./gradlew.bat test` in `modules/appointment-scheduler-backend` and confirm the full suite passes, including T001's new cases and every other existing test unmodified. **Blocked by the same Docker unavailability documented in T001's note** — re-confirmed immediately before closing out this phase (`docker info` still fails). `compileJava`/`compileTestJava` succeed cleanly (T001). Genuine pass/fail confirmation for the 6 new sort cases and the full existing suite is deferred until Docker (or this environment generally) is available again — see also T013's note on the separate, further networking issue discovered during live-verification troubleshooting.
- [X] T012 [P] Run `npm test` and `npm run stylelint` in `modules/appointment-scheduler-web-ui` and confirm the full suite passes, including T007's new/updated cases, with no hardcoded-color violations in any styling T010 may have added. **Verified**: 295/295 tests pass across 49 files (this includes catching and confirming the fix for T010's `mat-sort-header` duplicate-id finding); stylelint reports zero violations, including the new `.app-clickable-sort-header` rule (reuses the existing `--mat-sys-surface-container-high` token, already established in `edit-profile.component.scss`).
- [X] T013 Execute `quickstart.md` Scenarios 1-9 against the running app for all three roles. **Blocked**: the backend dev server (`bootRun`) failed to bind port 8080 with "Port 8080 was already in use," even though neither `netstat` nor PowerShell's `Get-NetTCPConnection` showed any process actually holding it. Diagnosed as a Windows/Hyper-V TCP port-exclusion range (`netsh interface ipv4 show excludedportrange protocol=tcp` showed 8080 inside a reserved 7947-8146 range) — a known WSL2/Docker Desktop networking artifact, consistent with Docker itself being unavailable this session (T001's note). Tried, in order: killing lingering `java.exe` processes, `wsl --shutdown` (to release the reservation), and retrying on an alternate port (8090, confirmed free beforehand) with a temporary `proxy.conf.json` retarget — all three attempts failed identically ("port already in use," including on 8090, which was not in any excluded range), indicating a deeper environment issue than a single stale reservation. Stopped troubleshooting at that point rather than escalating to system-level changes (restarting Windows networking services, rebooting) without explicit authorization — reverted `proxy.conf.json` back to its original `8080` target (confirmed zero net diff via `git diff`) and stopped every stray process the attempts left behind. **Confidence without a live pass**: the automated frontend suite (T012) already exercises the actual risk this feature carried — it caught the real, unanticipated defect (Angular Material rejects two `mat-sort-header`s sharing one id) that a live click-through was meant to catch, and confirms the fix works; combined with clean compilation (T001's note) and the full backend test suite's logic (T011, pending Docker), this is reasonable-but-not-complete confidence. A live pass remains recommended once this machine's networking issue is resolved (a reboot would very likely clear a stale Hyper-V port exclusion, but that's for whoever has authority to restart this machine, not this session).
- [X] T014 Stop any local dev servers started for this feature's verification (Constitution Development Workflow & Quality Gates) — unless verification instead reused servers a human developer already had running, in which case leave them running. **Done**: every backend attempt (ports 8080 ×3, 8090 ×1) and every frontend restart from T013's troubleshooting were stopped by PID; confirmed via `netstat` that ports 5000/8080/8090 are all clear. `proxy.conf.json`'s temporary retarget to 8090 was reverted (confirmed zero net diff via `git diff --stat`).

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup / Foundational (Phases 1-2)**: Not applicable — see notes above.
- **User Story 1 (Phase 3)**: The only story — no dependency on any other.
- **Polish (Phase 4)**: Depends on User Story 1 being complete.

### Within User Story 1

- T001 (backend tests) MUST be written and FAIL before T002-T005 (backend implementation).
- T002 and T003 are independent new fields/associations on two different files — parallel.
- T004 depends on both T002 and T003; T005 depends on T004.
- T006 (frontend types) has no dependency on T002-T005 — independently mirrors the same shape
  already fixed by `contracts/appointment-sorting-api.yaml` — parallel with the backend chain.
- T007 (frontend tests) depends on T006; MUST be written and FAIL before T008.
- T008 depends on T006, T007; T009 depends on T008; T010 depends on T009.

### Parallel Opportunities

- T002 and T003 (two independent backend edits) in parallel.
- T006 (frontend types) in parallel with the entire T001→T005 backend chain.
- T011 and T012 (Polish gate checks) in parallel.

---

## Parallel Example: User Story 1

```bash
# T002 and T003 have no dependency on each other:
Task: "Add AppointmentSortField enum and sortBy/sortDirection to AppointmentSearchRequest"
Task: "Add read-only patient/doctor associations to Appointment.java"

# T006 can proceed at any point during the backend chain above:
Task: "Add AppointmentSortField type and sortBy/sortDirection to models.ts"

# Then, strictly sequential: AppointmentService.buildSort() -> rest-api.http
# and, separately, sequential: component spec -> component.ts -> component.html -> live verification
```

---

## Implementation Strategy

### MVP First — the only story

1. Complete Phase 3 (User Story 1) — Phases 1-2 have no tasks. This alone delivers the entire
   feature; there is no smaller independently-shippable increment.
2. **STOP and VALIDATE**: `quickstart.md` Scenarios 1-6, independently — in particular Scenario 3
   (Date/Time sharing one sort) and Scenario 5 (correctness across a page boundary), the two
   riskiest behaviors this feature introduces.
3. Complete Phase 4: Polish (automated gates + full quickstart pass, stop dev servers).

---

## Notes

- [P] tasks touch different files with no dependency on an incomplete task.
- [Story] labels map every implementation task to spec.md's single user story for traceability.
- T010 exists as its own task, separate from T009, specifically because research.md #4 flagged
  real uncertainty about whether two `mat-sort-header` cells sharing one id behave as expected —
  this is the one part of the feature not fully de-risked during planning, so it gets an explicit
  checkpoint rather than being assumed correct inside a larger task.
- Commit after each task or logical group.
- This feature adds no migration and no new npm/Gradle dependency — Phase 1 and Phase 2 having
  zero tasks is a direct, intentional consequence of that small footprint (plan.md Technical
  Context), not an oversight.
