# Implementation Plan: User Data Restructuring

**Branch**: `021-user-data-restructuring` | **Date**: 2026-08-24 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `appointment-scheduler-specs/021-user-data-restructuring/spec.md`

## Summary

A backend-only restructuring with no new end-user-facing behavior, in three parts. **User Story
1**: `patient_details` (already the right table, existing since feature 011) is extended in place
to absorb `emergency_contacts` and `clinical_history_summaries` (both merge; `medications`,
`allergies`, and `consent_records` do not — they're 1:N or append-only, a structurally different
kind of data, confirmed against the actual migration history) plus `users.biologicalSex`/
`personalPhone`, via a two-step forward-only migration (backfill, then drop — Constitution
Principle IV). **User Story 2**: `GET /clinics/me/doctors` and `GET /clinics/me/patients` return
small, purpose-built list types instead of the heavyweight `UserResponse` — which surfaced one
real gap during research: the Doctors table's expanded row has no detail fetch of its own today
(unlike the Patients table, which already lazily fetches on expand), so a new
per-doctor-detail endpoint and a matching frontend change are required to avoid silently blanking
that row. **User Story 3**: `MeController` renames to `UserInfoController`; `ProfileController`
splits along a boundary its own code already draws — the four endpoints already Patient-only in
practice move to a new `PatientDetailsController`, which also gains the combined-read endpoint
those four never had on their own.

## Technical Context

**Language/Version**: Java 25 + Spring Boot 3 (backend); TypeScript 5.9 in Angular 21 strict mode
(frontend, for the two consequential UI touch-points — the Edit Profile page's two-call split and
the Doctors list's new lazy-fetch-on-expand).

**Primary Dependencies**: No new dependency on either side — this is a reorganization of existing
entities, repositories, services, controllers, and components, not new technology.

**Storage**: PostgreSQL. Two new forward-only migrations (`V14`, `V15`) — the first extends
`patient_details` and backfills it from the three sources being retired; the second drops those
sources only once the backfill is confirmed applied (Constitution Principle IV's "explicit,
documented multi-step migration plan" for a destructive change).

**Testing**: Backend — new coverage for the migration's data-preservation guarantee and the
no-section-clobbers-another guarantee (research.md #4, the single highest-risk behavior in this
feature); every existing test touching `PatientDetails`/`EmergencyContact`/
`ClinicalHistorySummary`/`ProfileService`/`ProfileCompletionService`/`ProfileController`/
`MeController`/the two list endpoints is updated for the new class/path/field names it now
exercises, with the assertions themselves unchanged (SC-002) — this is a large, mechanical volume
of test updates, not a small one, and tasks.md must inventory it completely rather than
discover missed cases during implementation. Frontend — updated specs for
`EditProfileComponent` (now two API calls for a Patient session), `DoctorListComponent` (new
lazy-fetch-on-expand, mirroring `PatientListComponent`'s existing pattern), and both onboarding
services' changed return types.

**Target Platform**: Same as prior features — Spring Boot backend as a Docker image on AWS ECS;
Angular frontend via `ng build`, served from S3/CloudFront.

**Project Type**: web (both `modules/appointment-scheduler-backend` and
`modules/appointment-scheduler-web-ui` are touched).

**Performance Goals**: SC-003 — a smaller list-endpoint payload with no loss of any row-rendered
field, achieved by the two new purpose-built list response types (research.md #5's
`DoctorListResponse`/`PatientListResponse`).

**Constraints**: Constitution Principle II (contract-first —
`contracts/user-data-restructuring-api.yaml` before code; every moved/new/changed endpoint gets an
updated `rest-api.http` entry; layered architecture preserved throughout — this feature
reorganizes which controller/service owns which endpoint, it never lets business logic leak into a
controller). Principle III (`EditProfileComponent`/`DoctorListComponent` are the only two
components with real logic changes; both extend an already-established pattern rather than
inventing a new one — `PatientListComponent`'s existing lazy-fetch-on-expand for
`DoctorListComponent`, and the existing per-section-endpoint pattern for the new
`PatientDetailsController` split). Principle IV (the two-step migration above; every foreign-key
constraint the three merging tables already enforce is preserved on the extended
`patient_details` table). Principle V (test coverage as described in Testing above — this
principle's gate is the one most worth watching closely given this feature's volume of touched
tests). Principle VI (`patient_details` is extended, not replaced, avoiding an unforced table
rename; `DoctorSummaryResponse` is left untouched rather than widened for a need only one of its
three consumers has — research.md #5; two new small response types over one bloated shared type or
a caller-conditional branch, per Principle II).

**Scale/Scope**: Backend — 2 new migrations; 1 entity changed (`User`, fields removed), 1 entity
extended (`PatientDetails`, fields added), 2 entities removed (`EmergencyContact`,
`ClinicalHistorySummary`) with their repositories; 4 services changed
(`ProfileService`, `ClinicalHistoryService`, `ProfileCompletionService`, `PatientService`); 1
controller renamed (`MeController`), 1 controller split into two
(`ProfileController`/new `PatientDetailsController`), 1 new controller method
(`DoctorController`'s new per-doctor-detail endpoint); DTO changes across `UserResponse`,
`MyProfileResponse`, 2 new response types (`PatientDetailsResponse`, plus
`DoctorListResponse`/`PatientListResponse` for the list endpoints). Frontend — 2 components with
real logic changes (`EditProfileComponent`, `DoctorListComponent`), 2 onboarding services'
return-type changes, `shared/models.ts` updated throughout. No new component, no new route.

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Principle | Gate | Status |
|---|---|---|
| I. Spec-Driven Development | Spec approved, zero open `[NEEDS CLARIFICATION]` markers (the one real fork resolved directly in spec.md); research.md documents every decision with alternatives considered and rejected | PASS |
| II. Contract-First Backend (Spring Boot) | `contracts/user-data-restructuring-api.yaml` written before code; layered architecture preserved — this feature moves *which* controller/service owns an endpoint, never lets logic leak into a controller; every moved/new/changed endpoint gets a `rest-api.http` entry | PASS |
| III. Component-Driven Frontend (Angular) | `DoctorListComponent`'s new lazy-fetch mirrors `PatientListComponent`'s already-established pattern exactly, rather than inventing a new one; `EditProfileComponent`'s two-call split follows the same "services own HTTP calls, components render" rule already in place | PASS |
| IV. Data Integrity & Schema Governance (PostgreSQL) | Two-step forward-only migration (backfill, then drop) for a destructive schema change, per this principle's own explicit requirement; every FK constraint the three merging tables enforce today is preserved on the extended `patient_details` | PASS |
| V. Test-First & Automated Quality Gates | New coverage for the migration's data-preservation and no-section-clobbers-another guarantees (this feature's two highest-risk behaviors); every existing test touching a changed file updated for new names/paths with assertions unchanged (SC-002) — tasks.md must inventory this completely, not discover gaps during implementation | PASS |
| VI. Simplicity, Naming Clarity & Proportionate Security | `patient_details` extended rather than replaced (research.md #1); `DoctorSummaryResponse` left untouched rather than widened past what two of its three consumers need (research.md #5); two small purpose-built list types over one shared/branching type (Principle II) | PASS |

No violations identified. Complexity Tracking table below is empty — this feature's size is
inherent to restructuring a core, widely-read data model, not a discretionary architectural
choice; every individual decision within it is the smallest option considered (research.md).

**Post-Phase 1 re-check**: Reviewed after Phase 1 design (data-model.md, contracts/,
quickstart.md) — no new violations. Confirmed no column-name collision exists across the three
merging tables (data-model.md), confirmed the exact six backend files that read/write the merging
data (research.md #3, including the one file a name-based search alone would have missed), and
confirmed `PatientProfileView`'s shape needs no change, only its construction site (research.md
#7) — the risk of an incomplete inventory going into tasks.md is the main thing this re-check was
for, and it now has one.

## Project Structure

### Documentation (this feature)

```text
appointment-scheduler-specs/021-user-data-restructuring/
├── plan.md              # This file (/speckit-plan command output)
├── research.md          # Phase 0 output (/speckit-plan command)
├── data-model.md        # Phase 1 output (/speckit-plan command)
├── quickstart.md        # Phase 1 output (/speckit-plan command)
├── contracts/
│   └── user-data-restructuring-api.yaml   # Phase 1 output — OpenAPI delta
└── tasks.md              # Phase 2 output (/speckit-tasks command - NOT created by /speckit-plan)
```

### Source Code (repository root)

```text
modules/appointment-scheduler-backend/          # Java 25 + Spring Boot 3
├── src/main/resources/db/migration/
│   ├── V14__consolidate_patient_details.sql        # NEW — add columns, backfill from the 3 sources
│   └── V15__drop_merged_patient_tables.sql          # NEW — drop emergency_contacts, clinical_history_summaries, users.biological_sex/personal_phone
├── src/main/java/com/appointmentscheduler/
│   ├── model/
│   │   ├── User.java                        # CHANGED — biologicalSex/personalPhone removed
│   │   ├── PatientDetails.java              # CHANGED — gains emergency-contact + clinical-history-summary + biologicalSex/personalPhone fields
│   │   ├── EmergencyContact.java            # REMOVED
│   │   └── ClinicalHistorySummary.java      # REMOVED
│   ├── repository/
│   │   ├── EmergencyContactRepository.java  # REMOVED
│   │   └── ClinicalHistorySummaryRepository.java  # REMOVED
│   ├── dto/
│   │   ├── UserResponse.java                # CHANGED — biologicalSex/personalPhone removed
│   │   ├── ProfileDtos.java                 # CHANGED — MyProfileResponse narrows; new PatientDetailsResponse
│   │   └── (new list-response types)        # NEW — DoctorListResponse, PatientListResponse (in AppointmentDtos.java or their own file, matching where DoctorSummaryResponse already lives)
│   ├── controller/
│   │   ├── MeController.java → UserInfoController.java   # RENAMED, no behavior change
│   │   ├── ProfileController.java           # CHANGED — narrows to Section 1 + doctorDetails
│   │   ├── PatientDetailsController.java    # NEW — the four moved endpoints + GET /me/patient-details
│   │   ├── DoctorController.java            # CHANGED — listDoctors() response type; gains GET /{doctorId}/profile
│   │   └── PatientController.java           # CHANGED — listPatients() response type
│   └── service/
│       ├── ProfileService.java              # CHANGED — writes/reads move to the merged patient_details row
│       ├── ClinicalHistoryService.java      # CHANGED — writes move to patient_details
│       ├── ProfileCompletionService.java    # CHANGED — all four Patient-table checks read patient_details
│       ├── PatientService.java              # CHANGED — getPatientProfileView() calls two services now
│       └── DoctorService.java               # CHANGED — new per-doctor-detail method; listDoctorsForClinic() maps to the new list type
├── src/test/java/com/appointmentscheduler/  # Broad update — see plan.md Technical Context
└── rest-api.http                            # CHANGED — every moved/new/changed endpoint

modules/appointment-scheduler-web-ui/           # Angular 21 + Angular Material
├── src/app/
│   ├── shared/models.ts                     # CHANGED — throughout, matching the DTO changes above
│   ├── core/edit-profile/edit-profile.component.ts(+.html+.spec.ts)  # CHANGED — two calls for a Patient session
│   ├── onboarding/doctor-onboarding/
│   │   ├── doctor-onboarding.service.ts     # CHANGED — listDoctors() return type; new getDoctorProfile()
│   │   └── doctor-list.component.ts(+.html+.spec.ts)  # CHANGED — lazy-fetch-on-expand, mirroring patient-list
│   └── onboarding/patient-onboarding/
│       └── patient-onboarding.service.ts    # CHANGED — listPatients() return type only
```

**Structure Decision**: A full-stack feature with a genuinely large backend surface (a core data
model touched by every service that reads Patient-specific data) but a narrow, well-contained
frontend surface (two components with real changes, confirmed by reading every current consumer
directly rather than assuming). No new component, service, or route.

## Complexity Tracking

*No Constitution Check violations — this table intentionally left empty.*
