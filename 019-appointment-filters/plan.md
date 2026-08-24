# Implementation Plan: Appointment Filters

**Branch**: `019-appointment-filters` | **Date**: 2026-08-24 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `appointment-scheduler-specs/019-appointment-filters/spec.md`

## Summary

Replace the Appointments page's two hardcoded, unfiltered tables ("Scheduled" and "Past
appointments") with one unified, immediately-filterable list, extending feature 013's existing
criteria/paging mechanism (`AppointmentCriteria`, `AppointmentSpecifications`,
`POST .../appointments/search`) with two new optional dimensions — `doctorIds` and `patientIds` —
rather than introducing a new query mechanism. Status, From date (default today), and To date
(default today + 2 months) become filter controls whose native change events trigger an immediate
re-search at page 0; a Clinic Admin and a Patient additionally get a Doctor filter, and a Doctor
and a Clinic Admin additionally get a Patient filter, both multi-select-with-checkboxes and both
narrowable by typing. Three of the four filter-option lists reuse existing, already-authorized
roster endpoints as-is (`GET /clinics/me/doctors`, `GET /clinics/me/patients` — research.md #2/#3);
only the Patient-facing Doctor filter needs one new endpoint, `GET /me/doctors` (research.md #4).

## Technical Context

**Language/Version**: Java 25 + Spring Boot 3 (backend); TypeScript 5.9 in Angular 21 strict mode
(frontend) — unchanged from feature 013.

**Primary Dependencies**: Backend — the existing `AppointmentSpecifications` (feature 013) gains
two more `Specification<Appointment>` factory methods; the existing `UserRepository` gains one new
derived-query method (`findByClinicIdInAndRole`, generalizing the existing
`findByClinicIdAndRole`); `ClinicPatientAssociationRepository` (feature 001) is reused unchanged.
No new package. Frontend — Angular Material's `mat-select multiple` and `mat-datepicker` (both
already used elsewhere in this app), with a new small shared `MultiSelectFilterComponent`
(checkbox multi-select + client-side type-to-search) since the Doctor and Patient filters need
identical interaction logic (Principle VI: two genuinely identical uses justify one extraction, not
premature abstraction). No new npm dependency.

**Storage**: PostgreSQL — no schema change. Every field this feature filters or looks up on
(`Appointment.state`/`date`, `User.clinicId`/`role`, `ClinicPatientAssociation`) already exists.

**Testing**: Backend — `AppointmentServiceTest`/`AppointmentControllerIT` gain cases for
`doctorIds`/`patientIds` filtering (including combined with other criteria, and an out-of-scope id
yielding zero rather than another clinic's data); a new `PatientControllerIT` case covers
`GET /me/doctors` across more than one clinic; a new `UserRepositoryTest` (or equivalent) case
covers `findByClinicIdInAndRole`. Frontend — `patient-onboarding.service.spec.ts` gains the new
`listMyDoctors` case (mirroring its existing `listMyClinics` case); `appointments-list.component.spec.ts`
is substantially rewritten for the unified table and its filter controls, now injecting the
existing `DoctorOnboardingService`/`PatientOnboardingService` for filter options alongside
`AppointmentService`; a new `multi-select-filter.component.spec.ts` covers the shared
checkbox-multi-select-with-search control in isolation.

**Target Platform**: Same as prior features — Spring Boot backend as a Docker image on AWS ECS;
Angular frontend via `ng build`, served from S3/CloudFront.

**Project Type**: web (both `modules/appointment-scheduler-backend` and
`modules/appointment-scheduler-web-ui` are touched).

**Performance Goals**: SC-001/SC-002 (zero button clicks beyond the filter selections themselves;
100% of filter changes reflected as part of the same interaction) are the concrete targets this
feature exists to hit — every filter control's native change event triggers the search directly,
with no intermediate confirmation step.

**Constraints**: Constitution Principle II (contract-first —
`contracts/appointment-filters-api.yaml` covers the extended criteria and the one new endpoint
before implementation; `rest-api.http` gains one new entry for `GET /me/doctors`; layered
architecture preserved throughout). Principle III (the new `MultiSelectFilterComponent` is a small,
reusable, independently testable component; `AppointmentService` — not the component — owns every
new HTTP call, including the new `GET /me/doctors`; the appointments list itself stays
server-paginated, while the small, bounded doctor/patient option lists are deliberately not paginated,
per research.md #5's citation of Principle III's own "backing data can grow unbounded" scope). Principle
V (new/updated backend and frontend tests as listed above). Principle VI (reuse three existing
endpoints outright rather than building four new ones — research.md #2-#4 — and extend the existing
`AppointmentSpecifications`/`AppointmentCriteria` mechanism rather than inventing a new one —
research.md #1).

**Scale/Scope**: Backend — one changed DTO (`AppointmentCriteria` gains `doctorIds`/`patientIds`),
one changed specifications helper (`AppointmentSpecifications` gains `doctorIdIn`/`patientIdIn`),
one changed repository (`UserRepository` gains one derived method), one changed controller
(`PatientController` gains `GET /me/doctors`) — no new controller. Frontend — one changed service
(`PatientOnboardingService` gains `listMyDoctors`, alongside its existing `listMyClinics`;
`AppointmentService`'s existing search methods already carry the extended `AppointmentCriteria`
with no method-signature change), one substantially-rewritten component
(`AppointmentsListComponent` — unified table, filter controls, one paginator instead of two,
injecting the existing `DoctorOnboardingService`/`PatientOnboardingService` for filter options),
one new small shared component (`MultiSelectFilterComponent`, used twice within the rewritten
component). No new route, no schema migration.

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Principle | Gate | Status |
|---|---|---|
| I. Spec-Driven Development | Spec approved (one clarification resolved, zero open markers) before this plan; research.md explicitly cites feature 013 (the mechanism being extended) and feature 018 (the immediately-preceding `data-model.md`-inclusion precedent it follows instead of, with reasoning) | PASS |
| II. Contract-First Backend (Spring Boot) | `contracts/appointment-filters-api.yaml` written before controller code; layered architecture preserved (`PatientController` → `PatientService`/repositories, matching the existing file's own pattern); the new `GET /me/doctors`'s inline `Role.PATIENT` check mirrors that same file's existing `GET /me/clinics` check verbatim rather than introducing an inconsistent style; `rest-api.http` gets one new entry | PASS |
| III. Component-Driven Frontend (Angular) | Every new/reused HTTP call is owned by a service, never called directly from a component — the one new call by `PatientOnboardingService` (alongside its existing, identically-shaped `listMyClinics`), the other three filter-option calls by the existing `DoctorOnboardingService`/`PatientOnboardingService`, and appointment search itself unchanged on `AppointmentService`; the new `MultiSelectFilterComponent` is small, standalone, and independently testable; the appointments list itself remains server-paginated (unchanged mechanism) — only the small, clinic-bounded doctor/patient option lists are unpaginated, justified in research.md #5 as outside Principle III's "can grow unbounded" scope, consistent with this app's existing unpaginated Doctors/Patients management screens | PASS |
| IV. Data Integrity & Schema Governance (PostgreSQL) | No schema change — no new migration | PASS |
| V. Test-First & Automated Quality Gates | New backend cases for `doctorIds`/`patientIds` filtering and the new endpoint; new frontend specs for the rewritten component and the new shared filter component | PASS |
| VI. Simplicity, Naming Clarity & Proportionate Security | Three of four filter-option sources reuse existing endpoints outright, zero new DTOs for them (research.md #2/#3); the one new endpoint reuses the existing `DoctorSummaryResponse` (research.md #4); the new shared filter component is justified by two genuinely identical, adjacent uses, not spéculative reuse (Technical Context above) | PASS |

No violations identified. Complexity Tracking table below is empty.

**Post-Phase 1 re-check**: Reviewed after Phase 1 design (data-model.md, contracts/,
quickstart.md) — no new violations. Confirmed the two new `AppointmentCriteria` fields combine
through the exact same null-skipping `Stream.of(...).reduce(Specification::and)` chain
`AppointmentService.search()` already uses (data-model.md), and that an out-of-scope
`doctorIds`/`patientIds` value can only narrow to zero results, never widen past the caller's
existing authorization scope (FR-017, data-model.md).

## Project Structure

### Documentation (this feature)

```text
appointment-scheduler-specs/019-appointment-filters/
├── plan.md              # This file (/speckit-plan command output)
├── research.md          # Phase 0 output (/speckit-plan command)
├── data-model.md        # Phase 1 output (/speckit-plan command)
├── quickstart.md        # Phase 1 output (/speckit-plan command)
├── contracts/
│   └── appointment-filters-api.yaml   # Phase 1 output — OpenAPI delta (extended criteria + GET /me/doctors)
└── tasks.md             # Phase 2 output (/speckit-tasks command - NOT created by /speckit-plan)
```

### Source Code (repository root)

```text
modules/appointment-scheduler-backend/          # Java 25 + Spring Boot 3
├── src/main/java/com/appointmentscheduler/
│   ├── dto/
│   │   └── AppointmentDtos.java                 # CHANGED — AppointmentCriteria gains doctorIds/patientIds
│   ├── controller/
│   │   └── PatientController.java               # CHANGED — gains GET /api/v1/me/doctors (Patient only)
│   ├── service/
│   │   ├── AppointmentService.java              # CHANGED — search() wires the two new criteria dimensions
│   │   └── PatientService.java                  # CHANGED — gains a method backing GET /me/doctors
│   └── repository/
│       ├── AppointmentSpecifications.java       # CHANGED — gains doctorIdIn(List<UUID>), patientIdIn(List<UUID>)
│       └── UserRepository.java                  # CHANGED — gains findByClinicIdInAndRole(List<UUID>, Role)
├── src/test/java/com/appointmentscheduler/
│   ├── integration/
│   │   ├── AppointmentControllerIT.java         # CHANGED — new cases for doctorIds/patientIds filtering
│   │   └── PatientControllerIT.java             # CHANGED — new case for GET /me/doctors
│   └── (service/repository unit tests, as applicable) # CHANGED — new cases for the new specification/query methods
└── rest-api.http                                # CHANGED — one new entry for GET /me/doctors

modules/appointment-scheduler-web-ui/           # Angular 21 + Angular Material
├── src/app/
│   ├── shared/models.ts                         # CHANGED — AppointmentCriteria gains doctorIds/patientIds
│   ├── onboarding/patient-onboarding/
│   │   ├── patient-onboarding.service.ts        # CHANGED — gains listMyDoctors(), alongside existing listMyClinics()
│   │   └── patient-onboarding.service.spec.ts   # CHANGED
│   └── scheduling/appointments/
│       ├── appointments-list.component.ts        # CHANGED — unified list/state, filter controls, one paginator;
│       │                                          # injects DoctorOnboardingService/PatientOnboardingService for options
│       ├── appointments-list.component.html      # CHANGED — filter controls row + single table, replacing the two
│       ├── appointments-list.component.scss      # CHANGED — layout for the new filter-controls row
│       ├── appointments-list.component.spec.ts   # CHANGED
│       └── multi-select-filter/                  # NEW — shared checkbox-multi-select-with-search control
│           ├── multi-select-filter.component.ts
│           ├── multi-select-filter.component.html
│           └── multi-select-filter.component.spec.ts
```

**Structure Decision**: A full-stack feature touching both existing modules, extending existing
files far more than adding new ones — the only new files are one small, twice-reused frontend
component (justified above) and no new backend controller/service/repository, only new methods on
existing ones (research.md #1-#4).

## Complexity Tracking

*No Constitution Check violations — this table intentionally left empty.*
