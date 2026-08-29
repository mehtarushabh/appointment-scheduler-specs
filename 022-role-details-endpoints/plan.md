# Implementation Plan: Role Details Endpoints

**Branch**: `022-role-details-endpoints` | **Date**: 2026-08-24 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `appointment-scheduler-specs/022-role-details-endpoints/spec.md`

## Summary

Continuing directly from feature 021, this feature does three things. **User Story 1**: a Doctor's
specialty and a Patient's personal phone each move off the shared Basic Information
endpoint/response onto their own independently-saved section — specialty gets a new
`GET/PATCH /me/doctor-details` (mirroring the find-or-create discipline `patient_details` already
uses), personal phone gets a new `PATCH /me/patient-details/personal-phone` alongside its existing
read on `PatientDetailsResponse`. Clinic Admin and System Admin each gain a matching, currently-
empty `GET /me/{role}-details` endpoint so the pattern is uniform across all four roles, with no
new table for either (nothing to store yet). **User Story 2**: `GET/PATCH /me/profile` moves into
`UserInfoController` (deleting `ProfileController`, now empty) and narrows to exactly what the
application needs to operate — Basic Information plus a restored `profileComplete` flag — fetched
once per shell mount and reused, so a Patient's login no longer triggers a fetch of their entire
insurance/emergency-contact/clinical-history/consents record merely to grey out one nav link.
**User Story 3**: `biologicalSex` moves back onto `users` as a field every role has, collected at
Doctor and Clinic Admin account creation the same way name/date of birth/address already are —
Patient onboarding is untouched, still supplied by the Patient themselves later.

## Technical Context

**Language/Version**: Java 25 + Spring Boot 3 (backend); TypeScript 5.9 in Angular 21 strict mode
(frontend).

**Primary Dependencies**: No new dependency on either side.

**Storage**: PostgreSQL. Two new forward-only migrations (`V16`, `V17`) — the first re-adds
`users.biological_sex` and backfills it from `patient_details`; the second drops
`patient_details.biological_sex` only once the backfill is confirmed applied (Constitution
Principle IV), mirroring feature 021's own V14/V15 split. No new table for Clinic Admin or System
Admin detail (research.md #6) — their endpoints return a fixed, empty, code-computed response.

**Testing**: Backend — new coverage for the migration's data-preservation guarantee, Doctor's
specialty and Patient's personal phone saving independently (research.md #5, extending feature
021's own no-clobber guarantee to this new field), and Biological Sex being required for
Doctor/Clinic-Admin onboarding but absent from Patient onboarding; every existing test touching
`User`, `PatientDetails`, `ProfileService`, `ProfileController`, `ProfileCompletionService`, or a
Doctor/Clinic-Admin onboarding request updated for the new class/path/field/required-ness it now
exercises, assertions themselves unchanged (SC-003). Frontend — updated specs for
`ProfileService`'s new cache, `AppShellComponent`'s changed fetch target, `EditProfileComponent`'s
new Doctor-specialty panel, and the three onboarding forms (Doctor, both Clinic Admin paths)
gaining a required field.

**Target Platform**: Same as prior features — Spring Boot backend as a Docker image on AWS ECS;
Angular frontend via `ng build`, served from S3/CloudFront.

**Project Type**: web (both `modules/appointment-scheduler-backend` and
`modules/appointment-scheduler-web-ui` are touched).

**Performance Goals**: SC-001 — a Patient's login-time fetch measurably smaller than today's
(`MyProfileResponse` instead of `PatientDetailsResponse`), achieved by research.md #7's frontend
caching change.

**Constraints**: Constitution Principle II (contract-first —
`contracts/role-details-endpoints-api.yaml` before code; layered architecture preserved for the
three new, currently-data-free controllers just as much as the two with real data; every
new/changed endpoint gets a `rest-api.http` entry; a minimal, purpose-built response per consumer
rather than one endpoint's shape branching by role — the four detail endpoints are separate types
precisely to avoid that). Principle III (`EditProfileComponent`'s new Doctor panel reuses the
existing self-contained-section-component pattern rather than inventing the heavier section-list
machinery for a two-item case, research.md #8). Principle IV (the two-step V16/V17 migration;
every foreign-key/constraint `patient_details`/`users` already enforce is preserved). Principle V
(test coverage as described in Testing above). Principle VI (no table for Clinic Admin/System
Admin detail until a real field exists — research.md #6; `User`'s constructor is not widened for a
field that was never constructor-bound even before feature 021 — research.md #1; Doctor's Edit
Profile gets a second panel, not a full section-list, proportionate to having exactly one extra
field).

**Scale/Scope**: Backend — 2 new migrations; `User` regains 1 field, `PatientDetails` loses 1
field; 3 new controllers (`DoctorDetailsController`, `ClinicAdminDetailsController`,
`SystemAdminDetailsController`), 1 controller deleted (`ProfileController`, merged into
`UserInfoController`); 3 new services (`DoctorDetailsService`, `ClinicAdminDetailsService`,
`SystemAdminDetailsService`), `ProfileService`/`PatientDetailsService`/`ProfileCompletionService`
changed; DTO changes across `MyProfileResponse`, `UpdateMyProfileRequest`,
`PatientDetailsResponse`, `UserOnboardingRequest`, `DoctorOnboardingRequest`, plus 5 new small
DTOs. Frontend — `ProfileService` gains a cache; `AppShellComponent`, `EditProfileComponent`
changed; 1 new section component (Specialty); 3 onboarding forms gain a field; `models.ts` updated
throughout. No new route.

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Principle | Gate | Status |
|---|---|---|
| I. Spec-Driven Development | Spec approved, zero open `[NEEDS CLARIFICATION]` markers; research.md cites feature 021 as the precedent it builds on rather than re-deriving the find-or-create discipline or the migration-splitting rationale from scratch | PASS |
| II. Contract-First Backend (Spring Boot) | `contracts/role-details-endpoints-api.yaml` written before code; layered architecture preserved even for the two data-free controllers (still controller → service, no inline logic); every new/changed endpoint gets a `rest-api.http` entry; four separate small response types instead of one branching by role | PASS |
| III. Component-Driven Frontend (Angular) | Doctor's new Specialty panel reuses the existing self-contained-section-component pattern (`InsuranceSectionComponent` et al.) rather than the heavier section-list machinery, matched to actually having one extra field (research.md #8) | PASS |
| IV. Data Integrity & Schema Governance (PostgreSQL) | Two-step forward-only migration (backfill, then drop) for a destructive schema change, per this principle's own explicit requirement; no speculative table created for Clinic Admin/System Admin detail | PASS |
| V. Test-First & Automated Quality Gates | New coverage for the migration, the two independently-saved-section guarantees, and the onboarding-required-ness split; every existing test touching a changed file updated for new names/paths with assertions unchanged (SC-003) | PASS |
| VI. Simplicity, Naming Clarity & Proportionate Security | `User`'s constructor unchanged (research.md #1 — the field was never constructor-bound); no table for two roles with nothing to store; Doctor's UI change sized to one extra field, not a speculative multi-section framework | PASS |

No violations identified. Complexity Tracking table below is empty.

**Post-Phase 1 re-check**: Reviewed after Phase 1 design (data-model.md, contracts/,
quickstart.md) — no new violations. Confirmed `UserOnboardingRequest` is genuinely shared by both
Clinic-Admin-creation paths and confirmed `PatientOnboardingRequest` is a fully separate record
(research.md #2, verified by reading the actual DTOs rather than assuming from names) — the risk
of accidentally requiring biological sex on Patient onboarding was the main thing this re-check
was for, and it's now confirmed not to happen.

## Project Structure

### Documentation (this feature)

```text
appointment-scheduler-specs/022-role-details-endpoints/
├── plan.md              # This file (/speckit-plan command output)
├── research.md          # Phase 0 output (/speckit-plan command)
├── data-model.md        # Phase 1 output (/speckit-plan command)
├── quickstart.md         # Phase 1 output (/speckit-plan command)
├── contracts/
│   └── role-details-endpoints-api.yaml   # Phase 1 output — OpenAPI delta
└── tasks.md              # Phase 2 output (/speckit-tasks command - NOT created by /speckit-plan)
```

### Source Code (repository root)

```text
modules/appointment-scheduler-backend/          # Java 25 + Spring Boot 3
├── src/main/resources/db/migration/
│   ├── V16__restore_biological_sex_on_users.sql     # NEW — add column, backfill from patient_details
│   └── V17__drop_biological_sex_from_patient_details.sql  # NEW — drop only after backfill confirmed
├── src/main/java/com/appointmentscheduler/
│   ├── model/
│   │   ├── User.java                        # CHANGED — biologicalSex regained (not constructor-bound)
│   │   └── PatientDetails.java              # CHANGED — biologicalSex removed
│   ├── dto/
│   │   ├── UserOnboardingRequest.java       # CHANGED — biologicalSex added, required
│   │   ├── DoctorDtos.java                  # CHANGED — DoctorOnboardingRequest gains biologicalSex
│   │   ├── PatientOnboardingRequest.java    # UNCHANGED — confirms no biological sex here
│   │   ├── ProfileDtos.java                 # CHANGED — MyProfileResponse/UpdateMyProfileRequest narrow; PatientDetailsResponse gains personalPhone; new UpdatePersonalPhoneRequest
│   │   └── DoctorDetailsDtos.java           # NEW — DoctorDetailsResponse, UpdateDoctorDetailsRequest, ClinicAdminDetailsResponse, SystemAdminDetailsResponse (or split per file, matching ProfileDtos's grouping convention)
│   ├── controller/
│   │   ├── UserInfoController.java          # CHANGED — gains GET/PATCH /me/profile
│   │   ├── ProfileController.java           # DELETED — merged into UserInfoController
│   │   ├── DoctorDetailsController.java     # NEW
│   │   ├── ClinicAdminDetailsController.java # NEW
│   │   ├── SystemAdminDetailsController.java # NEW
│   │   ├── PatientDetailsController.java    # CHANGED — gains PATCH .../personal-phone
│   │   ├── DoctorController.java            # CHANGED — onboardDoctor() unaffected in shape, request DTO now requires biologicalSex
│   │   └── ClinicAdminController.java, ClinicController.java  # UNCHANGED at controller level (UserOnboardingRequest DTO change covers both)
│   └── service/
│       ├── ProfileService.java              # CHANGED — narrows further, regains ProfileCompletionService dependency, drops DoctorDetailsRepository
│       ├── ProfileCompletionService.java    # CHANGED — isBasicInformationComplete reads two tables
│       ├── PatientDetailsService.java       # CHANGED — personalPhone read/write
│       ├── DoctorDetailsService.java        # NEW — moves applyDoctorDetails's body from ProfileService
│       ├── ClinicAdminDetailsService.java   # NEW — role check + fixed empty response
│       ├── SystemAdminDetailsService.java   # NEW — role check + fixed empty response
│       ├── DoctorService.java               # CHANGED — onboardDoctor() sets biologicalSex
│       ├── ClinicAdminService.java          # CHANGED — onboardClinicAdmin() sets biologicalSex
│       └── ClinicService.java               # CHANGED — onboardClinic() sets biologicalSex on first Clinic Admin
├── src/test/java/com/appointmentscheduler/  # Broad update — see Testing above
└── rest-api.http                            # CHANGED — every new/changed endpoint

modules/appointment-scheduler-web-ui/           # Angular 21 + Angular Material
├── src/app/
│   ├── shared/models.ts                     # CHANGED — matching the DTO changes above
│   ├── shared/profile/profile.service.ts    # CHANGED — gains in-memory cache (research.md #7)
│   ├── core/shell/app-shell.component.ts    # CHANGED — reads profileComplete from cached /me/profile
│   ├── core/edit-profile/edit-profile.component.ts(+.html+.spec.ts)  # CHANGED — new Doctor specialty panel
│   ├── doctor-profile/                      # NEW — mirrors patient-profile/'s structure
│   │   ├── doctor-profile.service.ts
│   │   └── specialty-section/specialty-section.component.ts(+.html+.spec.ts)
│   ├── patient-profile/patient-profile.service.ts  # CHANGED — personalPhone read/write
│   ├── onboarding/doctor-onboarding/add-doctor-dialog/  # CHANGED — Biological Sex field
│   ├── onboarding/clinic-onboarding/clinic-onboarding-form.component.*  # CHANGED — Biological Sex field on firstClinicAdmin
│   └── onboarding/clinic-admin-onboarding/clinic-admin-onboarding-form.component.*  # CHANGED — Biological Sex field
```

**Structure Decision**: A full-stack feature, backend-heavier than the frontend (three small new
controller/service pairs plus two changed ones), with a narrow, well-contained frontend surface
(one new section component mirroring an existing pattern, three onboarding forms each gaining one
field, and one caching change touched by two existing components). No new route.

## Complexity Tracking

*No Constitution Check violations — this table intentionally left empty.*
