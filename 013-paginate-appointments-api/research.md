# Phase 0 Research: Paginate Appointments API

All items below were decided from the spec (including its resolved clarification), the project
constitution, and inspection of the existing backend/frontend codebases — none require external
NEEDS CLARIFICATION follow-up.

## 1. Replace the two existing GET list endpoints with POST .../search, not new parallel endpoints

- **Decision**: `GET /api/v1/me/appointments` and `GET /api/v1/clinics/me/appointments` are
  replaced outright by `POST /api/v1/me/appointments/search` and
  `POST /api/v1/clinics/me/appointments/search`. There is no old GET endpoint left in parallel.
- **Rationale**: The user explicitly asked for "a request body, where we can add a criteria" — a
  GET request is the wrong tool for that (GET request bodies are non-standard and unsupported by
  many HTTP clients/proxies), so the endpoint has to become a POST. A bare `POST
  /api/v1/me/appointments` would be ambiguous next to this app's existing `POST /api/v1/appointments`
  (booking, a genuine create), so the `/search` suffix makes the intent unambiguous — a common,
  idiomatic REST pattern for "list with a complex filter that doesn't fit in query params." Since
  this app's only consumer of these two endpoints is its own frontend (no external API clients),
  replacing rather than versioning alongside the old endpoint is the simplest option that fully
  satisfies Constitution Principle VI (avoid unneeded complexity/parallel surface area).
- **Alternatives considered**: Keeping the GET endpoints and adding new POST `/search` endpoints
  alongside them — rejected as needless duplication with no real consumer needing the old shape;
  encoding criteria as GET query parameters instead of a body — rejected because the spec's own
  FR-008 explicitly wants room for criteria to grow (more fields, combinations) without redesigning
  the request shape, which a flat query-string quickly stops scaling for.

## 2. One small, reusable criteria object, not per-endpoint filter parameters

- **Decision**: Both new endpoints accept the same shape:
  ```
  AppointmentSearchRequest { criteria: AppointmentCriteria, page: int, size: int }
  AppointmentCriteria { states: List<AppointmentState> (nullable/empty = any), dateOnOrAfter: LocalDate (nullable), dateOnOrBefore: LocalDate (nullable) }
  ```
  Every current call site is expressible with just these three criteria fields:
  - Clinic Admin/Doctor home: `states=[SCHEDULED]`, `dateOnOrBefore=today` (no lower bound) —
    covers both "Today's appointments" and "Overdue appointments" in one request (FR-002).
  - Patient home: `states=[SCHEDULED]`, `dateOnOrAfter=today`, `dateOnOrBefore=today+6` (FR-003).
  - Appointments tab's Scheduled table: `states=[SCHEDULED]`, no date bounds, paged 50 at a time.
  - Appointments tab's Past-appointments table: `states=[CANCELLED, COMPLETED]`, no date bounds,
    paged 50 at a time.
- **Rationale**: A single, named criteria shape (rather than one-off query parameters per call
  site) is exactly what FR-008 asks for — a foundation a later feature can extend (e.g., a
  `doctorId` or a free-text `patientNameContains` field) by adding one nullable field, not by
  redesigning the request or adding new endpoints.
- **Alternatives considered**: A generic, fully dynamic filter DSL (arbitrary field/operator/value
  triples) — rejected as more complexity than three concretely-needed fields justify today
  (Constitution Principle VI); separate DTOs per endpoint (one for "home" queries, one for "tab"
  queries) — rejected since it's the exact same three fields either way, just used with different
  values.

## 3. Server-side query building: Spring Data JPA Specifications

- **Decision**: Add `AppointmentRepository extends JpaSpecificationExecutor<Appointment>` alongside
  its existing `JpaRepository`, and a small `AppointmentSpecifications` helper class building one
  `Specification<Appointment>` per criteria field (state-in, date-on-or-after, date-on-or-before),
  combined with `Specification.allOf(...)` alongside the caller's own scope predicate
  (clinicId/doctorId/patientId equals).
- **Rationale**: The number of optional criteria combinations only grows as FR-008's future filters
  get added; hand-written derived query methods (`findByClinicIdAndStateInAndDateGreaterThanEqual...`)
  would multiply combinatorially with every new optional field, while Specifications compose
  cleanly — add one more `Specification` for a new criterion, no new query method needed.
- **Alternatives considered**: A handful of named derived-query methods for today's known
  combinations — rejected as the more brittle choice specifically because FR-008 asks for painless
  growth, and derived-method combinatorics are the opposite of that.

## 4. Response shape: a small, reusable `PageResponse<T>`

- **Decision**: `PageResponse<T> { items: List<T>, page: int, size: int, totalElements: long,
  totalPages: int }`, populated directly from Spring Data's own `Page<Appointment>` (via
  `appointmentRepository.findAll(spec, pageable)`), mapped to `AppointmentResponse` per item.
- **Rationale**: Spring Data's `Page<T>` already carries every field this needs; wrapping it in a
  small, explicit DTO (rather than serializing Spring's own `Page` type directly) keeps the JSON
  shape stable and controlled by this codebase rather than a third-party library's serialization
  quirks, and gives the Appointments tab everything it needs to show "1-50 of 237" and disable
  Next/Previous at the ends (FR-006, quickstart Scenario 2).
- **Alternatives considered**: Returning Spring's `Page<T>` (or `PagedModel<T>`) directly — rejected
  since its default JSON shape is more verbose than needed and ties the wire format to a Spring Data
  implementation detail rather than an explicit contract.

## 5. Page size: hard-capped server-side at 100, requested value used if smaller

- **Decision**: The backend clamps `size` to a maximum of 100 (returning 100 if a caller requests
  more) and requires `size >= 1`, `page >= 0`. The Appointments tab always requests `size=50`
  (FR-004). Each home dashboard requests `size=100` as a single, generous page and shows no paging
  UI at all — trusting that "today + overdue" or "one patient's upcoming week" naturally stays
  small (SC-002), rather than adding pagination controls to the dashboards themselves (never asked
  for in the spec).
- **Rationale**: A hard server-side cap is a lightweight, proportionate input-validation boundary
  (Constitution Principle VI) against an accidentally-or-deliberately huge `size` value, without
  adding elaborate rate-limiting the app's low-threat-profile doesn't call for. 100 comfortably
  covers realistic same-day/overdue or one-week-of-one-patient volumes without needing its own
  pager, while still being well short of "return everything."
- **Alternatives considered**: No server-side cap (trust the caller) — rejected as an unguarded
  input at a system boundary, which Principle VI explicitly still expects even in a low-threat app;
  a smaller cap (e.g. 50 everywhere) — rejected because the home dashboards are a single, one-shot
  fetch, and forcing them through the same 50-row ceiling as the tab's own explicit pager would risk
  silently truncating a legitimately large same-day/overdue list with no way to see the rest.

## 6. Frontend: real `MatPaginator` for the Appointments tab, one per table

- **Decision**: `AppointmentsListComponent` gets two independent `MatPaginator` instances — one
  under the Scheduled table, one under the Past-appointments table — each driving its own
  `page`/`pageSize` state and triggering its own `AppointmentService.searchMyAppointments`/
  `searchClinicAppointments` call on its `(page)` event. Existing decorative-only pagination
  chrome (feature 008, e.g. `doctor-list`/`patient-list`/`system-admin-home`) is untouched — this is
  the first screen to wire up **real** pagination behavior in this app.
- **Rationale**: `MatPaginator` is already available via the existing `@angular/material`
  dependency (no new package), and gives accessible First/Previous/Next/Last controls plus a
  built-in "X - Y of Z" range label for free, matching FR-006 and the range-display convention this
  app already uses elsewhere (Assumptions) without hand-rolling page-state tracking and disabled-
  state logic from scratch.
- **Alternatives considered**: Wiring the existing static icon-button set (`faAnglesLeft`,
  `faChevronLeft`, etc.) to manual page-state logic instead — rejected as reinventing what
  `MatPaginator` already provides, for a screen that has never had that decorative chrome to begin
  with (the Appointments tab currently has no pagination footer at all).

## 7. Home dashboards keep filtering "Today's" vs. "Overdue" client-side, over an already-small fetch

- **Decision**: `ClinicAdminHomeComponent`/`DoctorHomeComponent` still compute `todaysAppointments`/
  `pastDueAppointments` (feature 010/012) via `isToday`/`isPastDue` exactly as they do today — the
  only change is what they run those checks over: one small, already-filtered
  (`states=[SCHEDULED]`, `dateOnOrBefore=today`) page instead of a person's/clinic's entire
  appointment history.
- **Rationale**: The two-section split (Today's vs. Overdue) is a *display* concern, not a
  *fetching* concern — both sections' data is already guaranteed to be in that one small response,
  so partitioning it client-side is still the simplest correct approach (Constitution Principle
  VI), and it means feature 012's `isToday`/`isPastDue`/sort logic and its resolve-in-place
  (Complete/Cancel) behavior need no changes at all beyond the different data source.
- **Alternatives considered**: Two separate backend requests (one for "today," one for "overdue")
  — rejected as an unnecessary extra round trip for data the existing single-request criteria
  already returns together.

## 8. Existing tests for the two changed endpoints are rewritten, not preserved unmodified

- **Decision**: Unlike feature 011's zero-ripple design, this feature's API shape *is* deliberately
  changing (GET → POST, plain list → paged/criteria-scoped) for these two endpoints, so
  `AppointmentControllerIT`'s existing cases for `listMyAppointments`/`listClinicAppointments` are
  rewritten to exercise the new POST `.../search` contract, rather than expected to keep passing
  unmodified.
- **Rationale**: There is no way to change a request's HTTP method and body shape while also
  keeping call sites that exercise the old shape passing unmodified — that would be a contradiction,
  not a design choice. What *is* preserved unmodified: every other endpoint in this controller
  (booking, cancel, complete) and every other feature's test coverage, since nothing about those
  changes.
- **Alternatives considered**: None — this is a direct, unavoidable consequence of the endpoint
  contract itself changing.
