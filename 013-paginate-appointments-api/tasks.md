---

description: "Task list template for feature implementation"
---

# Tasks: Paginate Appointments API

**Input**: Design documents from `appointment-scheduler-specs/013-paginate-appointments-api/`

**Prerequisites**: [plan.md](./plan.md) (required), [spec.md](./spec.md) (required for user stories), [research.md](./research.md), [data-model.md](./data-model.md), [contracts/appointment-search-api.yaml](./contracts/appointment-search-api.yaml), [quickstart.md](./quickstart.md)

**Tests**: Included — per Constitution Principle V and this project's established convention
(`*ControllerIT` on the backend, `*.spec.ts` on the frontend for every new/changed behavior).

**Organization**: spec.md defines two user stories — US1 (P1, home dashboards) and US2 (P2, the
Appointments tab). Both depend on the same new backend search/paging endpoint, so that backend
work is its own Foundational phase rather than duplicated into each story. Backend paths are
relative to `modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/` (or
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
      `JpaSpecificationExecutor` (part of the existing `spring-boot-starter-data-jpa` dependency)
      and `MatPaginatorModule` (part of the existing `@angular/material` dependency) are both
      already available, just not yet used (research.md #3/#6)

**Checkpoint**: Confirmed no new dependency is required.

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Replace the two existing unfiltered GET list endpoints with the new criteria/paging
POST `.../search` endpoints both user stories depend on

**⚠️ CRITICAL**: No user story work can begin until this phase is complete, and its own final
verification (T010) must pass before proceeding

- [X] T002 [P] Create `dto/PageResponse.java`: a generic `record PageResponse<T>(List<T> items, int page, int size, long totalElements, int totalPages)` (data-model.md) — no dependency on any other new file
- [X] T003 [P] Add `AppointmentSearchRequest`/`AppointmentCriteria` records to `dto/AppointmentDtos.java`: `AppointmentCriteria(List<AppointmentState> states, LocalDate dateOnOrAfter, LocalDate dateOnOrBefore)` (all nullable) and `AppointmentSearchRequest(@Valid AppointmentCriteria criteria, @Min(0) int page, @Min(1) int size)` — corrected during implementation to drop a `@Max(100)` that would have *rejected* an oversized `size` instead of *clamping* it as research.md #5/data-model.md actually specify; the clamp itself lives in the service layer (T006), matching `contracts/appointment-search-api.yaml` exactly — no dependency on any other new file
- [X] T004 Update `repository/AppointmentRepository.java`: add `extends JpaSpecificationExecutor<Appointment>` alongside its existing `JpaRepository<Appointment, UUID>` — depends on nothing new
- [X] T005 Create `repository/AppointmentSpecifications.java`: static builder methods returning `Specification<Appointment>` for each optional criterion (`statesIn(List<AppointmentState>)`, `dateOnOrAfter(LocalDate)`, `dateOnOrBefore(LocalDate)`) plus scope predicates (`forClinic(UUID)`, `forDoctor(UUID)`, `forPatient(UUID)`), null-safe (a null/empty criterion returns `null`, filtered out before combining) — depends on T004
- [X] T006 Update `service/AppointmentService.java`: replace `listForPatient`/`listForDoctor`/`listForClinic` with `searchForPatient(UUID patientId, AppointmentSearchRequest request)`, `searchForDoctor(UUID doctorId, AppointmentSearchRequest request)`, `searchForClinic(UUID clinicId, AppointmentSearchRequest request)` — each builds the combined `Specification` (research.md #3) via a null-filtered `Stream.reduce(Specification::and)`, a `Pageable` sorted `date, startTime` ascending (data-model.md) with `size` clamped to `min(request.size(), 100)`, calls `appointmentRepository.findAll(spec, pageable)`, and maps the resulting `Page<Appointment>` to `PageResponse<AppointmentResponse>` — depends on T002, T003, T005
- [X] T007 Update `controller/AppointmentController.java`: replace `@GetMapping("/api/v1/me/appointments")`/`listMyAppointments` and `@GetMapping("/api/v1/clinics/me/appointments")`/`listClinicAppointments` with `@PostMapping("/api/v1/me/appointments/search")`/`@PostMapping("/api/v1/clinics/me/appointments/search")`, both taking `@Valid @RequestBody AppointmentSearchRequest` and returning `PageResponse<AppointmentResponse>`, dispatching to the new service methods by role exactly as the old GET endpoints did — depends on T006
- [X] T008 Update `modules/appointment-scheduler-backend/rest-api.http`: replace the old `GET /me/appointments`/`GET /clinics/{{clinicId}}/appointments`-style entries with `POST {{baseUrl}}/me/appointments/search` and `POST {{baseUrl}}/clinics/me/appointments/search` sample entries, each with a sample body matching one of data-model.md's four known criteria shapes — depends on T007
- [X] T009 Rewrite the `listMyAppointments`/`listClinicAppointments`-era cases in `src/test/java/com/appointmentscheduler/integration/AppointmentControllerIT.java` for the new `POST .../search` contract, and add new cases covering: a `states` filter narrows results correctly; `dateOnOrAfter`/`dateOnOrBefore` bounds narrow results correctly; `page`/`size` paging returns the right slice with correct `totalElements`/`totalPages`; a `size` above 100 is clamped to 100; a caller outside their own scope (e.g. a Doctor requesting another doctor's appointments) still cannot see them — depends on T007
- [X] T010 Run the full backend suite (a pre-existing `CrossClinicAccessIT` case also referenced the old `GET /clinics/me/appointments` endpoint and needed the same fix as `AppointmentControllerIT` — updated to the new `POST .../search` contract) (`./gradlew.bat test` in `modules/appointment-scheduler-backend`) and confirm it passes, including T009's rewritten and new cases — depends on T009

**Checkpoint**: `POST /me/appointments/search` and `POST /clinics/me/appointments/search` fully
replace the old GET endpoints, tested and passing, before any frontend work begins.

---

## Phase 3: User Story 1 - Home dashboards request only what they need (Priority: P1) 🎯 MVP

**Goal**: The Clinic Admin, Doctor, and Patient home dashboards each request only their own small,
criteria-scoped slice of appointments (today-or-before/SCHEDULED for Clinic Admin/Doctor; the
upcoming week/SCHEDULED for Patient) instead of fetching an entire appointment history and
filtering it client-side — with no visible change to what any of the three dashboards actually show.

**Independent Test**: For each of the three roles, open their home dashboard, confirm it shows
exactly what it showed before this feature (Today's + Overdue for Clinic Admin/Doctor; the
upcoming week for Patient), and confirm via the network tab that the request sent is the new,
small, criteria-scoped `POST .../search` call — not a request for the caller's entire history.

### Tests for User Story 1

> **NOTE**: Write these tests FIRST, ensure they FAIL before implementation

- [X] T011 [P] [US1] Update `shared/models.ts`: add `AppointmentCriteria`, `AppointmentSearchRequest`, `AppointmentPageResponse<T>` interfaces matching `contracts/appointment-search-api.yaml`
- [X] T012 [P] [US1] Update `scheduling/appointments/appointment.service.spec.ts`: replace the `listMyAppointments`/`listClinicAppointments` cases with `searchMyAppointments`/`searchClinicAppointments` cases asserting a `POST` to `/api/v1/me/appointments/search`/`/api/v1/clinics/me/appointments/search` with the given `AppointmentSearchRequest` as the body
- [X] T013 [P] [US1] Update `home/clinic-admin-home/clinic-admin-home.component.spec.ts`: assert `AppointmentService.searchClinicAppointments` is called with `{ criteria: { states: ['SCHEDULED'], dateOnOrBefore: '<today>' }, page: 0, size: 100 }` instead of `listClinicAppointments`; keep all existing "Today's appointments"/"Overdue appointments" behavioral assertions (features 010/012) passing unchanged against the new mocked response shape
- [X] T014 [P] [US1] Update `home/doctor-home/doctor-home.component.spec.ts`: same shape as T013, asserting `searchMyAppointments` with the same criteria
- [X] T015 [P] [US1] Update `home/patient-home/patient-home.component.spec.ts`: assert `AppointmentService.searchMyAppointments` is called with `{ criteria: { states: ['SCHEDULED'], dateOnOrAfter: '<today>', dateOnOrBefore: '<today+6>' }, page: 0, size: 100 }` instead of `listMyAppointments`; keep the existing "upcoming week" behavioral assertions passing unchanged

### Implementation for User Story 1

- [X] T016 [US1] Update `scheduling/appointments/appointment.service.ts`: replace `listMyAppointments()`/`listClinicAppointments()` with `searchMyAppointments(request: AppointmentSearchRequest)`/`searchClinicAppointments(request: AppointmentSearchRequest)`, each a `POST` to the new endpoint paths returning `Observable<AppointmentPageResponse<AppointmentResponse>>` — depends on T011, T012
- [X] T017 [US1] Update `home/clinic-admin-home/clinic-admin-home.component.ts`: call `searchClinicAppointments` with `{ criteria: { states: ['SCHEDULED'], dateOnOrBefore: toDateOnlyString(new Date()) }, page: 0, size: 100 }` in `ngOnInit`, storing `response.items` into the existing `appointments` signal; leave `todaysAppointments`/`pastDueAppointments` computed signals and `cancel()`/`complete()` methods unchanged (research.md #7) — depends on T016
- [X] T018 [US1] Update `home/doctor-home/doctor-home.component.ts`: same shape as T017, calling `searchMyAppointments` — depends on T016
- [X] T019 [US1] Update `home/patient-home/patient-home.component.ts`: call `searchMyAppointments` with `{ criteria: { states: ['SCHEDULED'], dateOnOrAfter: toDateOnlyString(today), dateOnOrBefore: <today+6> }, page: 0, size: 100 }` in `ngOnInit`, storing `response.items` into the existing `appointments` signal; leave the `upcoming` computed signal unchanged — depends on T016

**Checkpoint**: All three home dashboards are independently functional and testable — each now
fetches only its own small, criteria-scoped slice, with unchanged visible behavior.

---

## Phase 4: User Story 2 - The Appointments tab loads in manageable pages (Priority: P2)

**Goal**: The Appointments tab's Scheduled and Past-appointments tables each page independently at
50 records, fetching a further page only when the user explicitly asks for one.

**Independent Test**: Give a clinic/doctor/patient more than 50 appointments in a given state,
open the Appointments tab, confirm only the first 50 appear per table with a working paging
control, and confirm — via the network tab — that a further page is requested only after
explicitly selecting it, never in advance.

### Tests for User Story 2

> **NOTE**: Write these tests FIRST, ensure they FAIL before implementation

- [X] T020 [P] [US2] Update `scheduling/appointments/appointments-list.component.spec.ts` covering: on init, the Scheduled table requests page 0/size 50 with `states: ['SCHEDULED']`, and the Past-appointments table separately requests page 0/size 50 with `states: ['CANCELLED', 'COMPLETED']`; selecting the Scheduled table's next page requests page 1/size 50 for that table only, leaving the Past table's page untouched; a table's paginator reflects the response's `totalElements`; Complete/Cancel on a Scheduled row continues to remove it from that table's current page and show a success toast, exactly as before this feature

### Implementation for User Story 2

- [X] T021 [US2] Update `scheduling/appointments/appointments-list.component.ts`: replace the single unfiltered fetch with two independent paged fetches — a `scheduledPage`/`pastPage` pair of signals (each holding `{ items, totalElements }`), a `scheduledPageIndex`/`pastPageIndex` pair of signals, a `loadScheduled()`/`loadPast()` method pair calling `searchClinicAppointments`/`searchMyAppointments` (role-dispatched exactly as today) with `size: 50` and that table's own criteria/page index, invoked on init and again whenever that table's own `MatPaginator` emits a `(page)` event; `cancel()`/`complete()` continue to update the Scheduled table's current page array in place on success — depends on T016
- [X] T022 [US2] Update `scheduling/appointments/appointments-list.component.html`: add a `<mat-paginator>` under each table, bound to that table's own page-index/total-elements signals and `(page)` handler, with `[pageSize]="50"` and `[pageSizeOptions]="[50]"` (page size is fixed per FR-004, not user-selectable); add `MatPaginatorModule` to the component's `imports` array — depends on T021

**Checkpoint**: The Appointments tab's two tables are independently, fully paginated — the whole
feature is complete and independently testable end-to-end.

---

## Phase 5: Polish & Cross-Cutting Concerns

**Purpose**: Verify the whole feature end-to-end per `quickstart.md`

- [X] T023 [P] Run `./gradlew.bat test` in `modules/appointment-scheduler-backend` and confirm the full suite passes, including T009's rewritten/new cases and every other existing test unmodified
- [X] T024 [P] Run `npm test` and `npm run stylelint` in `modules/appointment-scheduler-web-ui` and confirm the full suite passes, including the new/updated specs from T012-T015 and T020, with no hardcoded-color violations
- [X] T025 Execute `quickstart.md` Scenarios 1-4 — verified live against the bulk-seeded dev database: the Clinic Admin dashboard fired exactly one `POST /clinics/me/appointments/search` request returning 12 SCHEDULED/on-or-before-today items (not the clinic's full multi-month history); the Appointments tab's Scheduled table paginator showed "1 – 50 of 1238" and the Past table "1 – 8 of 8"; clicking the Scheduled table's "Next page" fired exactly one new request (page 1, correctly continuing chronologically) while the Past table's request/page stayed untouched: confirm each home dashboard's request shape and unchanged behavior, confirm both Appointments-tab tables page independently at 50 records with forward-only-on-demand fetching, confirm the last-page/50-or-fewer edge cases, and confirm Complete/Cancel still update the view immediately
- [X] T026 Stop both dev servers started for verification (per the project's Development Workflow & Quality Gates) — including a leftover `ng serve` child process that survived the parent task being stopped, killed separately

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies — start immediately (verification only)
- **Foundational (Phase 2)**: Depends on Setup — BLOCKS both user stories entirely; its own final
  task (T010) is itself a hard gate — do not proceed into Phase 3/4 if it fails
- **User Story 1 (Phase 3)**: Depends on Foundational (T002-T010) completion
- **User Story 2 (Phase 4)**: Depends on Foundational (T002-T010) completion, and specifically on
  T016 (the frontend `AppointmentService` search methods) from User Story 1's implementation —
  T021/T022 cannot start until T016 exists, so in practice Phase 4 starts after T016 lands even
  though the rest of Phase 3 (T017-T019) can continue in parallel
- **Polish (Phase 5)**: Depends on both user stories being complete

### Within Foundational

- T002 and T003 (new DTOs) have no dependency on each other or on anything else new — parallel
- T004 (repository interface change) blocks T005 (Specifications, which reference the repository's
  new capability only indirectly, but conceptually follow it)
- T006 (service) depends on T002, T003, T005; T007 (controller) depends on T006; T008 (rest-api.http)
  depends on T007; T009 (tests) depends on T007; T010 (full suite) depends on T009

### Within User Story 1

- Tests (T011-T015) MUST be written and FAIL before their corresponding implementation
- T011 and T012 are independent of each other; T013/T014/T015 each depend only on T011 (the shared
  model types), not on each other — all can proceed in parallel
- T016 depends on T011 and T012; T017/T018/T019 each depend only on T016, not on each other —
  parallel once T016 lands

### Within User Story 2

- T020 depends on T016 (needs the search methods to exist to mock/assert against)
- T021 depends on T016 and is informed by T020 (test-first); T022 depends on T021

### Parallel Opportunities

- T002 and T003 (new backend DTOs) in parallel
- T011 and T012 (frontend model types + service spec) in parallel
- T013, T014, T015 (all three home-component specs) in parallel once T011 exists
- T017, T018, T019 (all three home-component implementations) in parallel once T016 exists
- T023 and T024 (Polish gate checks) in parallel

---

## Parallel Example: Foundational

```bash
# T002 and T003 have no dependency on each other:
Task: "Create dto/PageResponse.java"
Task: "Add AppointmentSearchRequest/AppointmentCriteria to dto/AppointmentDtos.java"

# Then, sequentially: AppointmentRepository -> AppointmentSpecifications -> AppointmentService -> AppointmentController -> rest-api.http -> AppointmentControllerIT -> full suite
```

## Parallel Example: User Story 1

```bash
# Once the Foundational phase is done:
Task: "Update shared/models.ts with the new request/response interfaces"
Task: "Update appointment.service.spec.ts for searchMyAppointments/searchClinicAppointments"

# Then, once appointment.service.ts (T016) exists, all three home components proceed in parallel:
Task: "Update clinic-admin-home.component.ts to call searchClinicAppointments"
Task: "Update doctor-home.component.ts to call searchMyAppointments"
Task: "Update patient-home.component.ts to call searchMyAppointments"
```

---

## Implementation Strategy

### MVP First — User Story 1

1. Complete Phase 1: Setup (verification only)
2. Complete Phase 2: Foundational (the new search/paging endpoint) — CRITICAL, blocks both
   stories, and its own T010 checkpoint must pass before continuing
3. Complete Phase 3: User Story 1 (all three home dashboards) — this alone fixes the reported slow
   Clinic Admin dashboard, and is independently shippable
4. **STOP and VALIDATE**: Confirm quickstart.md Scenario 1 (home dashboards' request shapes)
5. Complete Phase 4: User Story 2 (the Appointments tab's real pagination)
6. **STOP and VALIDATE**: Run the remaining quickstart.md scenarios
7. Complete Phase 5: Polish (automated gates + final validation, stop dev servers)

---

## Notes

- [P] tasks = different files, no dependencies
- [Story] label maps task to specific user story for traceability
- T007/T009/T010 are the highest-risk tasks in this feature — the endpoint's HTTP method and
  request/response shape are both changing, and there is no way to keep the old GET-endpoint test
  cases passing unmodified through that (research.md #8) — they are rewritten deliberately, not by
  oversight.
- Commit after each task or logical group
- Stop at any checkpoint to validate independently
