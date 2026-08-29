# Phase 0 Research: Appointments Table Sorting

This feature extends feature 013's (`013-paginate-appointments-api`) paging mechanism and feature
019's (`019-appointment-filters`) `AppointmentSearchRequest` — the same request/response shapes
both already established — with a new `sortBy`/`sortDirection` pair, rather than introducing a
separate sorting mechanism.

## 1. Sorting must happen in the database query, not in application memory or the browser

**Decision**: Sorting is expressed as a `Sort` passed into the existing
`appointmentRepository.findAll(specification, pageable)` call in `AppointmentService.search()`,
alongside the existing filter `Specification`. No row is ever fetched, sorted, and re-paged in
Java or in the browser.

**Rationale**: FR-007 requires the sort to be correct across the entire filtered result set, not
just the current page — and this table is already real, server-backed-paginated (feature 013),
specifically because its backing data can grow unbounded (Constitution Principle III). Fetching
every filtered row into memory just to sort it in Java (or, worse, in the browser) before slicing
out one page would defeat the exact problem feature 013 was built to solve, and would violate
Principle III's "backing data can grow unbounded" pagination mandate in spirit even though the
fetch would technically happen server-side. A database `ORDER BY` is the only mechanism that stays
correct at any result-set size without fetching more than one page's worth of rows.

**Alternatives considered**:
- Fetch the full filtered set server-side, sort in Java, then slice the requested page —
  rejected: reintroduces the exact "download everything, discard most of it" problem feature 013
  eliminated, just moved from the browser to the backend.
- Sort only the currently-loaded page in the browser — rejected outright: this cannot satisfy
  FR-007 at all (a browser only ever has one page of rows to sort among), and would silently give
  a wrong impression of a global sort.

## 2. Sorting by Patient/Doctor name requires a read-only JOIN mapping on `Appointment`

**Decision**: Add two read-only `@ManyToOne` associations to the `Appointment` entity — `patient`
and `doctor` — mapped onto the *existing* `patient_id`/`doctor_id` columns via
`@JoinColumn(insertable = false, updatable = false)`. These exist solely so Spring Data JPA can
generate a `JOIN ... ORDER BY patient.first_name, patient.last_name` (or `doctor.*`) at the
database level. No migration, no schema change — both columns already exist and already carry a
foreign key to `users.id`.

**Rationale**: `Appointment` today only stores `patientId`/`doctorId` as plain `UUID` columns
(no relationship mapping) — `patientName`/`doctorName` are not real columns at all; they're
computed per-row in `AppointmentResponse.from(...)` via a separate `userRepository.findById(...)`
lookup (research predates this feature, feature 007). A plain `Sort.by("patientId")` would sort by
an opaque UUID, not alphabetically by name — meaningless to a user. Spring Data JPA's
property-path sorting (`Sort.by(direction, "patient.firstName", "patient.lastName")`) only works
through a *mapped* relationship; there is no way to sort through an unmapped foreign-key column via
the standard `Specification`/`Sort` API. Adding the two read-only associations is the smallest
change that makes this possible, and it changes nothing else: every existing `Specification`
(`forDoctor`, `doctorIdIn`, etc.) keeps using the existing plain `doctorId`/`patientId` fields
untouched, and `toResponse()`'s existing per-row lookup is left exactly as it is — this feature
does not touch how names are rendered, only how the list can be ordered.

**Alternatives considered**:
- Fetch the full filtered set and sort by name in Java — rejected for the same reason as
  decision #1 (defeats server-side pagination at scale).
- Denormalize a computed "patient full name" column onto `Appointment`, kept in sync on write —
  rejected: real added complexity (a new column, a new place that must never drift out of sync)
  for a problem a read-only JOIN mapping already solves with zero denormalization risk
  (Constitution Principle VI).

## 3. One `AppointmentSortField` per logical sort dimension — Date and Time share one value

**Decision**: A new backend enum, `AppointmentSortField { PATIENT_NAME, DOCTOR_NAME, DATE_TIME,
STATUS }`. `AppointmentSearchRequest` gains two new optional fields: `sortBy`
(`AppointmentSortField`, nullable) and `sortDirection` (Spring Data's own `Sort.Direction` —
`ASC`/`DESC` — reused directly rather than inventing a duplicate enum). Absent `sortBy` means
today's existing default (`date, startTime` ascending, unchanged — FR-010); absent `sortDirection`
with a present `sortBy` means ascending.

**Rationale**: FR-005 requires the Date and Time columns to behave as one shared sort no matter
which of the two headings is clicked. Modeling this as a single `DATE_TIME` enum value — which the
frontend sends regardless of which of the two headers the user actually clicked — makes this
correct by construction on the backend: there is only one code path, `Sort.by(direction, "date",
"startTime")`, and no way for the two columns to ever disagree or drift out of sync with each
other. The frontend's own UI state already has to unify Date/Time into one shared "active sort"
concept to satisfy FR-005's shared-indicator requirement (research.md #5) — sending one canonical
value for both is a natural consequence of that, not extra work.

**Alternatives considered**:
- Separate `DATE` and `TIME` sort fields, with the backend treating `TIME` as "sort by `startTime`
  only, ignoring `date`" — rejected: this is exactly the naive, fully-independent interpretation
  the user's own request explicitly ruled out ("date and time are sorted in 1 go").

## 4. Frontend: attempt Angular Material's own `matSort`/`mat-sort-header` before hand-rolling

**Decision**: Use `MatSortModule` (`<table matSort (matSortChange)="...">`, `<th mat-sort-header
="dateTime">` on *both* the Date and the Time header cells, `[disableClear]="true"` to enforce the
strict two-state ascending/descending toggle FR-003 requires with no third "unsorted" state) as the
primary approach, rather than a fully hand-rolled click handler and custom arrow icon.

**Rationale**: `@angular/material` is already a dependency (`MatSortModule` ships in it, like every
other Material module this app already uses); using it is more consistent with this app's heavy,
established reliance on Material components than a custom-built equivalent, and it already
provides the exact ascending/descending/arrow-icon behavior this feature needs out of the box.
Giving the Date and Time header cells the *same* `mat-sort-header` id (`"dateTime"`) is expected to
make both independently satisfy Material's own `sort.active === id` check once either is clicked —
so both correctly show the active-sort arrow (FR-006) with no custom synchronization code.

**Verification note for the implementation phase**: this two-cells-share-one-id pattern is a
standard use of `mat-sort-header`'s public API (an arbitrary string id, not required to be unique
enforced by Material itself), but has not been used elsewhere in this codebase yet, so tasks.md
must include an explicit check that both headers visually indicate the active sort together, not
only whichever was clicked. If it does not behave as expected, the fallback is a small,
purpose-built click handler plus a FontAwesome arrow icon (this app's one established icon
library, per Constitution Principle III) — the same "Material doesn't have this exact composite
control, so build the small piece it's missing" pattern already used for feature 019's
`MultiSelectFilterComponent`, not a wholesale custom table.

**Alternatives considered**:
- Hand-roll every sortable header's click handling and arrow icon from the start — rejected as the
  first choice: more custom code than necessary if Material's own directive already does this
  correctly, though kept as the documented fallback above.

## 5. Sort state lives in the same component-level filter state feature 019 already established

**Decision**: `AppointmentsListComponent` gains two more signals alongside its existing filter
signals (`status`, `dateOnOrAfter`, `dateOnOrBefore`, `selectedDoctorIds`, `selectedPatientIds`,
from feature 019) — `sortBy` and `sortDirection` — read by the same `search()` method that already
builds every other criteria field into one request.

**Rationale**: This is a direct, minimal extension of the exact mechanism feature 019 already put
in place — `search()` already rebuilds the full request from current component state on every
filter change; adding two more fields to that same request, updated by a `(matSortChange)` handler
that calls the same `search(0)` (FR-008: sorting resets to the first page), requires no new
data-flow pattern. Because sort state is separate from every filter signal and nothing clears it on
a filter change, FR-009 (filters preserve the active sort) holds without any special-case code.
