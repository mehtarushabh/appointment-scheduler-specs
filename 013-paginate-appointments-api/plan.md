# Implementation Plan: Paginate Appointments API

**Branch**: `013-paginate-appointments-api` | **Date**: 2026-08-23 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `appointment-scheduler-specs/013-paginate-appointments-api/spec.md`

## Summary

Replace the two existing unfiltered "list all my/my-clinic's appointments" endpoints with a small,
reusable criteria-and-paging mechanism, so every caller asks only for the appointments it actually
needs instead of downloading a person's or clinic's entire appointment history and discarding most
of it client-side (the root cause of the Clinic Admin dashboard's slow load). `GET
/api/v1/me/appointments` and `GET /api/v1/clinics/me/appointments` become `POST
/api/v1/me/appointments/search` and `POST /api/v1/clinics/me/appointments/search`, both accepting
`{ criteria: { states, dateOnOrAfter, dateOnOrBefore }, page, size }` and returning a paged
response. The Clinic Admin/Doctor home dashboards request `states=[SCHEDULED]`,
`dateOnOrBefore=today` (covering both "Today's appointments," feature 010, and "Overdue
appointments," feature 012, from one small request); the Patient home dashboard keeps its existing
upcoming-week criteria (resolved via clarification), now requested directly instead of filtered
client-side. The Appointments tab's Scheduled and Past-appointments tables each become
independently, really paginated (50 records per page, via `MatPaginator`), fetching a further page
only when the user asks for one (research.md #1-#6).

## Technical Context

**Language/Version**: Java 25 + Spring Boot 3 (backend); TypeScript 5.9 in Angular 21 strict mode
(frontend).

**Primary Dependencies**: Backend — existing Spring Data JPA `AppointmentRepository`, extended
with `JpaSpecificationExecutor<Appointment>` (part of the already-used `spring-boot-starter-data-jpa`
dependency, no new package) for building the criteria's optional predicates. Frontend — Angular
Material's `MatPaginatorModule` (part of the existing `@angular/material` dependency, not yet used
anywhere in this app). No new dependency on either side.

**Storage**: PostgreSQL — no schema change. Every criterion (state, date) is already a column on
the existing `appointments` table; this feature only changes how they're queried and paged, never
what's stored.

**Testing**: Backend — `AppointmentControllerIT`'s existing cases for the two changed endpoints are
rewritten against the new POST `.../search` contract (research.md #8); new cases cover criteria
filtering (state, date bounds) and paging (page/size, total counts, capped `size`). Frontend — new/
updated Vitest specs for `AppointmentService` (the two new search methods), `AppointmentsListComponent`
(per-table `MatPaginator` wiring, one fetch per page turn), and `ClinicAdminHomeComponent`/
`DoctorHomeComponent`/`PatientHomeComponent` (now calling the search methods with their own
criteria instead of `listMyAppointments`/`listClinicAppointments`).

**Target Platform**: Same as prior features — Spring Boot backend as a Docker image on AWS ECS;
Angular frontend via `ng build`, served from S3/CloudFront.

**Project Type**: web (both `modules/appointment-scheduler-backend` and
`modules/appointment-scheduler-web-ui` are touched).

**Performance Goals**: SC-001 (Clinic Admin home dashboard loads in under 2 seconds regardless of
historical appointment volume) and SC-002 (requested data no longer scales with total history) are
the concrete targets this feature exists to hit — achieved by narrowing every request to a small,
criteria-bounded, paged slice instead of the whole table.

**Constraints**: Constitution Principle II (contract-first — `contracts/appointment-search-api.yaml`
covers the two changed endpoints before implementation; both get updated `rest-api.http` entries;
layered architecture preserved: `AppointmentController` → `AppointmentService` →
`AppointmentRepository`/`AppointmentSpecifications`). Principle III (a new `AppointmentService`
method pair on the frontend owns the two new HTTP calls; `AppointmentsListComponent`/the three home
components only render/dispatch). Principle V (existing coverage for the two changed endpoints is
rewritten for the new contract, since the contract itself is what's changing — research.md #8; new
coverage added for criteria filtering, paging, and the capped page size). Principle VI (a single,
reusable three-field criteria object plus Spring Data's own `Specification`/`Page` support, rather
than a bespoke dynamic-filter engine or per-call-site endpoints — sized exactly to what FR-008 asks
for and no further).

**Scale/Scope**: Backend — one changed controller (two endpoints' method/path/body all change),
one changed service (two listing methods become criteria-and-page-aware), one changed repository
(gains `JpaSpecificationExecutor`), one new `AppointmentSpecifications` helper class, one new
generic `PageResponse<T>` DTO, one new `AppointmentSearchRequest`/`AppointmentCriteria` DTO pair.
Frontend — one changed shared service (`AppointmentService` gains two search methods, loses two
list methods), four changed components (`AppointmentsListComponent`,
`ClinicAdminHomeComponent`, `DoctorHomeComponent`, `PatientHomeComponent`) and their specs. No new
component, no new route, no schema migration.

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Principle | Gate | Status |
|---|---|---|
| I. Spec-Driven Development | Spec approved (clarification resolved, zero open markers) before this plan | PASS |
| II. Contract-First Backend (Spring Boot) | `contracts/appointment-search-api.yaml` written before controller code; layered architecture preserved; `rest-api.http` entries updated for both changed endpoints | PASS |
| III. Component-Driven Frontend (Angular) | `AppointmentService` owns both new HTTP calls; all four touched components only render/dispatch, matching the existing split | PASS |
| IV. Data Integrity & Schema Governance (PostgreSQL) | No schema change — same `appointments` table, no new migration | PASS |
| V. Test-First & Automated Quality Gates | `AppointmentControllerIT` rewritten for the new contract plus new criteria/paging cases; new frontend specs for the search methods and both changed screen types | PASS |
| VI. Simplicity, Naming Clarity & Proportionate Security | Single reusable criteria/page shape (research.md #2/#4), Spring Data's own `Specification`/`Page` support rather than a bespoke query engine (research.md #3), a proportionate server-side `size` cap (research.md #5) rather than unbounded input | PASS |

No violations identified. Complexity Tracking table below is empty.

**Post-Phase 1 re-check**: Reviewed after Phase 1 design (data-model.md, contracts/, quickstart.md)
— no new violations. Confirmed the criteria/paging shape is genuinely reusable across all four
current call sites (research.md #2) without any call-site-specific DTO, and that no other endpoint
in this controller (booking, cancel, complete) is affected.

## Project Structure

### Documentation (this feature)

```text
appointment-scheduler-specs/013-paginate-appointments-api/
├── plan.md              # This file (/speckit-plan command output)
├── research.md          # Phase 0 output (/speckit-plan command)
├── data-model.md        # Phase 1 output (/speckit-plan command)
├── quickstart.md         # Phase 1 output (/speckit-plan command)
├── contracts/
│   └── appointment-search-api.yaml   # Phase 1 output — OpenAPI delta for both POST .../search endpoints
└── tasks.md             # Phase 2 output (/speckit-tasks command - NOT created by /speckit-plan)
```

### Source Code (repository root)

```text
modules/appointment-scheduler-backend/          # Java 25 + Spring Boot 3
├── src/main/java/com/appointmentscheduler/
│   ├── dto/
│   │   ├── AppointmentDtos.java           # CHANGED — gains AppointmentSearchRequest, AppointmentCriteria
│   │   └── PageResponse.java              # NEW — generic { items, page, size, totalElements, totalPages }
│   ├── controller/
│   │   └── AppointmentController.java     # CHANGED — listMyAppointments/listClinicAppointments become
│   │                                       # POST .../search, request+return the new shapes
│   ├── service/
│   │   └── AppointmentService.java        # CHANGED — listForPatient/listForDoctor/listForClinic become
│   │                                       # searchForPatient/searchForDoctor/searchForClinic(criteria, pageable)
│   └── repository/
│       ├── AppointmentRepository.java     # CHANGED — adds `extends JpaSpecificationExecutor<Appointment>`
│       └── AppointmentSpecifications.java # NEW — builds the criteria's optional Specification predicates
├── src/test/java/com/appointmentscheduler/integration/
│   └── AppointmentControllerIT.java       # CHANGED — existing list-endpoint cases rewritten for the new
│                                           # contract; new cases for criteria filtering and paging
└── rest-api.http                          # Existing GET entries replaced with the new POST .../search entries

modules/appointment-scheduler-web-ui/           # Angular 21 + Angular Material
├── src/app/
│   ├── shared/models.ts                   # CHANGED — gains AppointmentCriteria/AppointmentSearchRequest/
│   │                                       # AppointmentPageResponse interfaces
│   ├── scheduling/appointments/
│   │   ├── appointment.service.ts         # CHANGED — listMyAppointments/listClinicAppointments replaced
│   │   │                                  # by searchMyAppointments/searchClinicAppointments
│   │   ├── appointment.service.spec.ts    # CHANGED
│   │   ├── appointments-list.component.ts  # CHANGED — per-table page state + MatPaginator wiring
│   │   ├── appointments-list.component.html # CHANGED — adds a MatPaginator under each table
│   │   └── appointments-list.component.spec.ts # CHANGED
│   └── home/
│       ├── clinic-admin-home/clinic-admin-home.component.ts(+.spec.ts)  # CHANGED — calls searchClinicAppointments
│       ├── doctor-home/doctor-home.component.ts(+.spec.ts)              # CHANGED — calls searchMyAppointments
│       └── patient-home/patient-home.component.ts(+.spec.ts)            # CHANGED — calls searchMyAppointments
```

**Structure Decision**: This is a full-stack feature touching both existing modules, with no new
component/route/table on either side — every change is to an existing controller/service/
repository/DTO set on the backend and an existing shared service plus four existing components on
the frontend (research.md #1-#7).

## Complexity Tracking

*No Constitution Check violations — this table intentionally left empty.*
