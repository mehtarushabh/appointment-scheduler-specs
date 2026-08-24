# Phase 0 Research: Appointment Filters

This feature extends the criteria/paging mechanism feature 013
(`013-paginate-appointments-api`) introduced — `AppointmentCriteria`,
`AppointmentSpecifications`, and the `POST .../search` endpoints — rather than replacing or
duplicating it. Every decision below either adds a new optional criteria dimension to that
existing mechanism or sources the two new filters' dropdown options from the smallest,
already-authorized existing endpoint that fits.

## 1. Doctor/Patient filtering mechanism: extend `AppointmentSpecifications`, not a new mechanism

**Decision**: Add `doctorIdIn(List<UUID>)` and `patientIdIn(List<UUID>)` to
`AppointmentSpecifications`, alongside the existing `statesIn`/`dateOnOrAfter`/`dateOnOrBefore`,
each returning `null` (skipped by the existing `Stream.of(...).filter(Objects::nonNull)` chain in
`AppointmentService.search()`) when the incoming list is null or empty. Add `doctorIds` and
`patientIds` fields to `AppointmentCriteria` (`List<UUID>`, nullable, same "absent/empty = no
restriction" convention as `states`).

**Rationale**: `AppointmentService.search()` already combines an authorization-scope
`Specification` (`forClinic`/`forDoctor`/`forPatient`) with every non-null criteria
`Specification` via `Stream.of(...).reduce(Specification::and)`. Adding two more optional,
independently-null-skippable specifications to that same stream is a direct, minimal extension of
an already-proven pattern — no new query-building mechanism, no new endpoint shape.

**Alternatives considered**:
- A separate `/appointments/search/by-doctor` style endpoint — rejected: the criteria object
  already models "narrow by zero or more optional dimensions," and every dimension is meant to
  combine with every other (FR-013); a separate endpoint would need its own combination logic,
  duplicating `search()`.
- Reusing the existing single-UUID `forDoctor(UUID)`/`forPatient(UUID)` methods (OR-ed together
  per selected id) instead of adding new `IN`-based methods — rejected: those two exist for
  authorization *scoping* (a Doctor's own id, always exactly one value, ANDed with everything
  else) and conflating them with a user-supplied multi-select filter risks a future change to one
  accidentally affecting the other. Keeping them separate, single-purpose methods matches this
  project's existing naming/intent split.

## 2. Doctor-filter options for a Clinic Admin: reuse `GET /clinics/me/doctors`

**Decision**: The frontend's Clinic-Admin-facing Doctor filter fetches its checkbox options from
the existing `GET /api/v1/clinics/me/doctors` (`DoctorController.listDoctors`,
`ClinicAccess.requireClinicAdmin`), unchanged. No new backend code.

**Rationale**: This endpoint already returns every doctor at the caller's own clinic — exactly the
set FR-007 needs for a Clinic Admin, already correctly authorized and already used today (Doctor
onboarding screen). Constitution Principle VI (avoid complexity the feature doesn't need) favors
reusing an existing, proven, exactly-fitting endpoint over adding a new one.

## 3. Patient-filter options for a Clinic Admin or a Doctor: reuse `GET /clinics/me/patients`

**Decision**: Both the Clinic-Admin-facing and the Doctor-facing Patient filter fetch their
checkbox options from the existing `GET /api/v1/clinics/me/patients`
(`PatientController.listPatients`, `ClinicAccess.requireClinicStaff` — already callable by both a
Clinic Admin and a Doctor of the same clinic). No new backend code.

**Rationale**: `requireClinicStaff` already authorizes exactly the two roles that need this filter
per FR-009, and the endpoint already returns exactly the caller's own clinic's patients — the same
list already powering the Doctor's and Clinic Admin's own "Patients" screens. One existing
endpoint cleanly serves both call sites; no branching or new DTO required.

## 4. Doctor-filter options for a Patient: new `GET /me/doctors` (the one genuinely new endpoint)

**Decision**: Add `GET /api/v1/me/doctors` to `PatientController` (Patient-only, mirroring the
existing `GET /api/v1/me/clinics`'s `Role.PATIENT` check), returning
`List<DoctorSummaryResponse>` — the distinct doctors across every clinic the calling Patient is
associated with (via `ClinicPatientAssociationRepository.findByPatientId`, then a new
`UserRepository.findByClinicIdInAndRole(List<UUID>, Role)`, mirroring the existing
`findByClinicIdAndRole(UUID, Role)` used by `DoctorService.listDoctorsForClinic`).

**Rationale**: No existing endpoint returns "doctors across every clinic a Patient belongs to" — a
Patient can be associated with more than one clinic (`GET /me/clinics`), so unlike the three cases
above, there is no single existing clinic-scoped roster call that already fits. Reuses the
existing `DoctorSummaryResponse` DTO (already the frontend's doctor-option shape, from the booking
flow's `listBookableDoctors`) rather than inventing a new one. Placed on `PatientController`
rather than `DoctorController`, following that controller's own existing precedent (its doc
comment already covers Patient onboarding *plus* "a Patient's own clinic list") of hosting small,
Patient-scoped "my own X" endpoints distinct from its Clinic-Admin-facing onboarding endpoints.

**Alternatives considered**:
- Deriving doctor options from the Patient's own appointment history (distinct doctors the patient
  has actually seen) instead of their clinics' full doctor rosters — considered because spec.md's
  Assumptions section describes filter options as limited to "people the viewer could actually
  have a matching appointment with." Rejected in favor of the roster-based approach for two
  reasons: (a) consistency — decisions #2 and #3 above are both roster-based (a Clinic Admin's
  Doctor filter already offers every clinic doctor, not just ones with an appointment yet), so an
  appointment-history-based Patient case would be the only inconsistent one of the four; (b)
  simplicity — a roster reuses an existing, already-correct pattern, while an appointment-history
  version requires a new distinct-projection query with no existing precedent. A Patient's clinic
  roster is bounded by clinic size (same order of magnitude as decisions #2/#3), not by system-wide
  doctor count, so it still satisfies the spirit of that assumption (never "every doctor in the
  system") even though it is not strictly limited to doctors with a prior appointment. This is a
  deliberate, minor refinement of that assumption, not a contradiction of any FR — selecting a
  doctor with zero shared appointments simply yields an empty (not erroneous) result, exactly as
  spec.md's own Edge Cases section already anticipates for an empty selection.
- An N+1 frontend fan-out (call the Patient's `/me/clinics`, then per-clinic
  `/clinics/{id}/doctors/bookable`) instead of one new endpoint — rejected: more client-side
  complexity and requests than a single server-side aggregation, and `.../doctors/bookable` also
  filters to *bookable* doctors specifically (a narrower, booking-flow-specific concept), not
  every doctor at the clinic.

## 5. Filter-option lists are fetched once and filtered client-side by the "type to search" box

**Decision**: Each multi-select's checkbox options are fetched once (on the Appointments page
loading, or on first opening that filter) from the endpoints in decisions #2-#4, then the "type to
search" input narrows which of the already-fetched options are *displayed* entirely client-side
(a simple substring match) — it never triggers a new HTTP request.

**Rationale**: Constitution Principle III's mandatory-server-pagination rule targets lists "whose
backing data can grow unbounded" — the appointments list itself. A clinic's doctor or patient
roster (decisions #2-#4) is bounded by clinic size, the same small, already-accepted order of
magnitude this app already renders unpaginated today (the existing Doctors/Patients management
screens list their full clinic roster in one unpaginated response). Filtering that small,
already-fetched list client-side as the user types is not the pattern Principle III prohibits.

## 6. Two-table screen becomes one filtered table, one paginator, one criteria state

**Decision**: `AppointmentsListComponent`'s two independent signal groups
(`scheduledAppointments`/`scheduledPageIndex`/`scheduledTotalElements` and their `past*`
counterparts), two `<table>` blocks, and two `MatPaginator`s collapse into one of each. A single
`filters` state (status, from date, to date, selected doctor ids, selected patient ids) feeds one
`search()` call whose resulting page replaces the single `appointments` signal. The `actions`
column is now always present in the column set for Clinic Admin/Doctor (never for Patient,
unchanged) instead of being present only in the old Scheduled table's column set — the existing
per-row `@if (canManage(appointment))` guard already renders it empty for a
Cancelled/Completed row, so no new row-level logic is needed, only the removal of the
table-level split.

**Rationale**: Directly implements the resolved Clarification in spec.md (one unified,
Status-filterable list replaces the two hardcoded tables). `canManage()`'s existing
`state === 'SCHEDULED'` check already correctly excludes non-Scheduled rows from showing the
Cancel/Complete buttons — unified into one table, that same per-row check is exactly what FR-014
requires, with nothing new to build for it.

## 7. Filters trigger their search immediately; no separate "Apply" action

**Decision**: Every filter control's own change event (`mat-select`'s `(selectionChange)`,
`mat-datepicker`'s `(dateChange)`) directly triggers a new `search()` call at page 0, matching
FR-002/FR-015. The "type to search" box inside a multi-select's panel is the only control that
does *not* trigger a search by itself (decision #5) — only checking/unchecking an option does.

**Rationale**: FR-002 is explicit that no separate "Search"/"Apply filters" action exists. Each
control's native change event already fires exactly once per discrete user choice (a date pick, a
checkbox toggle), so no debounce is needed for those — debounce/HTTP-avoidance only matters for
the free-text search-within-panel input, which decision #5 already keeps entirely client-side.

## 8. From/To date range stays valid via cross-bound `[min]`/`[max]`, not a validation message

**Decision**: The To-date picker's `[min]` is bound to the current From-date value, and the
From-date picker's `[max]` is bound to the current To-date value, using Angular Material
datepicker's native min/max support.

**Rationale**: FR-006 requires the system to never allow an invalid range. Preventing the invalid
selection at the picker UI (an out-of-range date simply cannot be picked) satisfies this more
directly and simply than allowing the pick and then showing a validation error, and needs no new
error-message UI.

## 9. `data-model.md` covers request/response shapes only, per feature 013's own precedent

**Decision**: This feature's `data-model.md` follows feature 013's own precedent (no persisted
entity, but real request/response shape changes worth documenting) rather than feature 018's
precedent (omit the file entirely, justified in plan.md) — feature 018 had no data or API shape of
any kind, while this feature genuinely extends `AppointmentCriteria` and adds one new endpoint's
response shape.
