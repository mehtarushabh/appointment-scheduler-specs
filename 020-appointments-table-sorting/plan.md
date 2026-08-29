# Implementation Plan: Appointments Table Sorting

**Branch**: `020-appointments-table-sorting` | **Date**: 2026-08-24 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `appointment-scheduler-specs/020-appointments-table-sorting/spec.md`

## Summary

Make every data-bearing column of the Appointments table (Patient, Doctor, Date, Time, Status)
sortable by clicking its heading, toggling ascending/descending on repeated clicks — extending
`AppointmentSearchRequest` (feature 013, extended by feature 019) with `sortBy`/`sortDirection`,
resolved server-side into a `Sort` passed alongside the existing filter `Specification`, so the
order stays correct across the entire filtered, paginated result set rather than only the visible
page. Sorting by Patient/Doctor name needs two new read-only `@ManyToOne` associations on
`Appointment` (mapped onto its already-existing `patient_id`/`doctor_id` columns — no migration) so
the database can join through to `User.firstName`/`lastName`; without them there is no column to
sort by, since names are computed per-row today, not stored on `Appointment`. Date and Time share
one sort dimension (`DATE_TIME`) regardless of which of the two columns is clicked, per the
recommendation resolved directly in spec.md's Clarifications — implemented via Angular Material's
`matSort`/`mat-sort-header` with both header cells given the same sort id.

## Technical Context

**Language/Version**: Java 25 + Spring Boot 3 (backend); TypeScript 5.9 in Angular 21 strict mode
(frontend) — unchanged from features 013/019.

**Primary Dependencies**: Backend — no new dependency; extends the existing
`AppointmentSearchRequest`/`AppointmentService.search()` (feature 013/019) and the existing
`Appointment` JPA entity with two read-only relationship mappings. Frontend — Angular Material's
`MatSortModule` (already part of the existing `@angular/material` dependency, not yet used
anywhere in this app — research.md #4).

**Storage**: PostgreSQL — no schema change. Both `patient_id`/`doctor_id` foreign-key columns
already exist and are already enforced (feature 007); the two new JPA associations are read-only
mappings onto them, not new columns.

**Testing**: Backend — new `AppointmentControllerIT`/service-level cases covering all four
`AppointmentSortField` values, confirming `DATE_TIME` produces an identical order regardless of
which of the two columns "chose" it, and confirming sort composes correctly with existing filter
criteria and pagination (the row expected first is first across page boundaries, not just within
one page). Frontend — updated `appointments-list.component.spec.ts` for the new sort-state
signals, the column-click-to-request mapping (including the shared `DATE_TIME` mapping for two
different columns), and that a sort change resets to page 0 while a filter change preserves the
active sort.

**Target Platform**: Same as prior features — Spring Boot backend as a Docker image on AWS ECS;
Angular frontend via `ng build`, served from S3/CloudFront.

**Project Type**: web (both `modules/appointment-scheduler-backend` and
`modules/appointment-scheduler-web-ui` are touched).

**Performance Goals**: SC-001 (a single click reorders the list immediately) and SC-003 (the order
stays correct across the entire filtered set, including across pages) — both achieved by pushing
the sort into the database query itself (research.md #1), never fetching more than the requested
page to sort in memory.

**Constraints**: Constitution Principle II (contract-first —
`contracts/appointment-sorting-api.yaml` written before code; `rest-api.http`'s existing
`.../appointments/search` sample entries get an updated example showing `sortBy`/`sortDirection`;
layered architecture preserved — no controller signature change, both endpoints' paths/methods are
untouched, only the request body they already accept grows two fields). Principle III (Material's
own `matSort`/`mat-sort-header` provides the sortable-header UI primitive, attempted before any
hand-rolled equivalent — research.md #4; `AppointmentsListComponent` extends its existing
`search()`-based data flow from feature 019 rather than a parallel mechanism; sorting is resolved
server-side specifically because the list it orders is real, server-backed-paginated data — pushing
it to the database, never sorting a fetched, unbounded set in the browser, is what Principle III's
pagination-correctness clause requires here). Principle IV (no migration; the two new associations
are read-only and map onto columns whose foreign-key constraints already exist). Principle V (new
backend and frontend test coverage as listed above). Principle VI (reuses Spring Data's own
`Sort.Direction` rather than a duplicate ASC/DESC enum; the read-only JOIN-mapping approach for
name-sorting was chosen specifically because it's the smallest change that works, with a
denormalized/computed-column alternative explicitly rejected as unneeded complexity — research.md
#2).

**Scale/Scope**: Backend — one changed entity (`Appointment` gains two read-only associations), one
changed DTO (`AppointmentSearchRequest` gains `sortBy`/`sortDirection`), one new enum
(`AppointmentSortField`), one changed service method (`search()`'s hardcoded `Sort.by(...)` becomes
a small request-driven helper). Frontend — one changed component
(`AppointmentsListComponent` + its template, adopting `MatSortModule`), one changed shared model
(`AppointmentSearchRequest`/new `AppointmentSortField` type in `models.ts`). No new component, no
new route, no schema migration — every file this feature touches already exists.

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Principle | Gate | Status |
|---|---|---|
| I. Spec-Driven Development | Spec approved with zero open `[NEEDS CLARIFICATION]` markers — the one significant design fork (merge Date/Time vs. shared-sort) was resolved directly in spec.md's Clarifications, per the user's own explicit request for a recommendation; research.md cites feature 013 (the mechanism extended) and feature 019 (the immediately prior extension of the same request shape) | PASS |
| II. Contract-First Backend (Spring Boot) | `contracts/appointment-sorting-api.yaml` written before controller/service code; layered architecture preserved (no controller signature change, endpoints' path/method untouched); `rest-api.http` gets an updated sample entry | PASS |
| III. Component-Driven Frontend (Angular) | Material's `matSort`/`mat-sort-header` is the sortable-header UI primitive (research.md #4); `AppointmentsListComponent` extends, not duplicates, its existing `search()`-based data flow; sorting is resolved server-side precisely because Principle III already requires this list to be real, server-backed-paginated data — sorting it anywhere but the database query would silently only ever be correct within one page | PASS |
| IV. Data Integrity & Schema Governance (PostgreSQL) | No migration — the two new JPA associations are read-only mappings onto already-existing, already-constrained foreign-key columns | PASS |
| V. Test-First & Automated Quality Gates | New backend cases per `AppointmentSortField` value plus the `DATE_TIME`-shared-across-two-columns case plus a sort+filter+pagination composition case; new frontend specs for sort-state and request-building | PASS |
| VI. Simplicity, Naming Clarity & Proportionate Security | Reuses `Sort.Direction` instead of a duplicate enum; reuses Material's own `matSort` before any hand-rolled fallback (research.md #4); the read-only JOIN-mapping approach for name-sorting is the minimal-footprint option, with a denormalized-column alternative explicitly rejected as unneeded complexity (research.md #2) | PASS |

No violations identified. Complexity Tracking table below is empty.

**Post-Phase 1 re-check**: Reviewed after Phase 1 design (data-model.md, contracts/,
quickstart.md) — no new violations. Confirmed the new `Sort` is passed into the exact same
`findAll(specification, pageable)` call every existing caller already uses, so authorization
scoping and every filter criterion from feature 019 remain completely unaffected by which sort is
active. Confirmed the two new `Appointment` associations are additive and read-only, touching
neither any existing `Specification` (which all still use the plain `patientId`/`doctorId`
columns) nor `toResponse()`'s existing name-lookup path. Confirmed `DATE_TIME` is a single
server-side code path, so the Date and Time columns can never resolve to a different order from
each other.

## Project Structure

### Documentation (this feature)

```text
appointment-scheduler-specs/020-appointments-table-sorting/
├── plan.md              # This file (/speckit-plan command output)
├── research.md          # Phase 0 output (/speckit-plan command)
├── data-model.md         # Phase 1 output (/speckit-plan command)
├── quickstart.md         # Phase 1 output (/speckit-plan command)
├── contracts/
│   └── appointment-sorting-api.yaml   # Phase 1 output — OpenAPI delta (sortBy/sortDirection)
└── tasks.md              # Phase 2 output (/speckit-tasks command - NOT created by /speckit-plan)
```

### Source Code (repository root)

```text
modules/appointment-scheduler-backend/          # Java 25 + Spring Boot 3
├── src/main/java/com/appointmentscheduler/
│   ├── dto/
│   │   └── AppointmentDtos.java           # CHANGED — AppointmentSearchRequest gains sortBy/
│   │                                       # sortDirection; new nested AppointmentSortField enum
│   ├── model/
│   │   └── Appointment.java               # CHANGED — gains read-only patient/doctor @ManyToOne
│   │                                       # associations (mapped onto existing FK columns)
│   └── service/
│       └── AppointmentService.java        # CHANGED — search()'s hardcoded Sort.by(...) becomes
│                                           # a small buildSort(request) helper
├── src/test/java/com/appointmentscheduler/integration/
│   └── AppointmentControllerIT.java       # CHANGED — new cases for every AppointmentSortField
└── rest-api.http                          # CHANGED — updated .../appointments/search sample entry

modules/appointment-scheduler-web-ui/           # Angular 21 + Angular Material
├── src/app/
│   ├── shared/models.ts                   # CHANGED — AppointmentSearchRequest gains sortBy/
│   │                                       # sortDirection; new AppointmentSortField type
│   └── scheduling/appointments/
│       ├── appointments-list.component.ts        # CHANGED — sort-state signals, MatSortModule,
│       │                                          # click-to-request mapping
│       ├── appointments-list.component.html      # CHANGED — matSort/mat-sort-header on each
│       │                                          # sortable column, shared id for Date/Time
│       └── appointments-list.component.spec.ts   # CHANGED
```

**Structure Decision**: A full-stack feature touching both existing modules with zero new files —
every change extends a file this application already has (research.md #1-#5). No new component,
service, route, or migration.

## Complexity Tracking

*No Constitution Check violations — this table intentionally left empty.*
