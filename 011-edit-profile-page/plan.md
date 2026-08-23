# Implementation Plan: Edit Profile Page

**Branch**: `011-edit-profile-page` | **Date**: 2026-08-22 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `appointment-scheduler-specs/011-edit-profile-page/spec.md`

## Summary

Activate the currently-disabled "Edit profile" account-menu item so every logged-in role (System
Admin, Clinic Admin, Doctor, Patient) can view and update their own first name, last name, date of
birth, and address on a new Edit Profile page styled consistently with the rest of the app's forms.
Per the clarification sessions (FR-012/FR-013, SC-005/SC-006), this feature **acts on** its
extensibility requirement now rather than just documenting it, shipping two concrete, independently
stored role-specific extensions: a Doctor's specialty (moved off the shared `users` table into its
own `doctor_details` table) and a Patient's three new optional insurance fields — insurance name,
group ID, member ID (a brand-new `patient_details` table). Both are exposed through the same
`GET`/`PATCH /api/v1/me/profile` endpoint pair as nullable, role-specific nested objects
(`doctorDetails`, `patientDetails`), demonstrating the extensibility mechanism with two real
examples instead of one hypothetical one. Critically, the specialty migration is designed so **no
existing consumer of `User.getSpecialty()` needs to change** (`UserResponse`, `DoctorSummaryResponse`,
`DoctorService`, every frontend screen that already shows specialty) — only `User.java`'s internal
storage changes, via a `@OneToOne` relationship that keeps the same public `getSpecialty()` method
delegating to the new table. This keeps a schema change that touches three previously-shipped
features (001, 005, 007) contained to one class, per Constitution Principle VI.

## Technical Context

**Language/Version**: Java 25 + Spring Boot 3 (backend); TypeScript 5.9 in Angular 21 strict mode
(frontend)

**Primary Dependencies**: Backend — existing Spring Data JPA (`UserRepository`, plus two new
repositories: `DoctorDetailsRepository`, `PatientDetailsRepository`), existing `AddressDto`/
`Address` embeddable (reused as-is), existing `AuthenticatedPrincipal` pattern (same as
`PasswordController`). Frontend — existing Angular Material form components, the existing shared
`AddressFormComponent`, and `AuthService.currentUser()` for role-conditional rendering. No new
dependency on either side.

**Storage**: PostgreSQL — **two new tables**, no changes to any other existing table's shape beyond
dropping one column:
- `doctor_details` (`user_id` PK/FK → `users.id`, `specialty NOT NULL`) — backfilled from every
  existing Doctor's `users.specialty`, which is then dropped from `users` as a separate,
  explicit destructive migration step (Constitution Principle IV).
- `patient_details` (`user_id` PK/FK → `users.id`, `insurance_name`/`group_id`/`member_id`, all
  nullable) — brand new, no backfill needed (these fields never existed before).

**Testing**: Backend — a new `ProfileControllerIT` (matching this project's existing
`*ControllerIT` convention). Frontend — `profile.service.spec.ts`, `edit-profile.component.spec.ts`
(vitest). Because dropping `users.specialty` is a schema change with existing consumers, the
**existing** `DoctorServiceIT`-style coverage (wherever `DoctorService.onboardDoctor` /
`listDoctorsForClinic` and `UserResponse`/`DoctorSummaryResponse` are already tested) MUST continue
to pass unmodified — that's the concrete proof the zero-ripple design (research.md #3) actually
holds.

**Target Platform**: Same as prior features — Spring Boot backend as a Docker image on AWS ECS;
Angular frontend via `ng build`, served from S3/CloudFront.

**Project Type**: web (both `modules/appointment-scheduler-backend` and
`modules/appointment-scheduler-web-ui` are touched).

**Performance Goals**: No feature-specific performance target; one extra indexed join
(`doctor_details`/`patient_details` on their PK/FK `user_id`) per profile read, negligible.

**Constraints**: Constitution Principle II (contract-first — `contracts/edit-profile-api.yaml`
covers the new endpoints; both get `rest-api.http` entries); Principle III (a new `ProfileService`
owns all new `HttpClient` calls; `EditProfileComponent` only renders/dispatches); **Principle IV is
the central constraint this time**: dropping `users.specialty` is a destructive schema change and
MUST ship as an explicit, reviewed, multi-step migration (create + backfill the new table first, in
its own migration; drop the old column in a separate, later migration) — never a single
migration that both moves data and drops the source column in one step; referential integrity is
enforced via FK constraints on both new tables' `user_id` columns. Principle V (new/changed backend
behavior gets an `IT`; existing tests touching `specialty` must still pass, unmodified, proving the
change is truly transparent to them). Principle VI (the two new tables are exactly what FR-012/013
ask for — no generic dynamic-field engine; the zero-ripple design for `doctorDetails` is the more
conservative, less invasive of the two options considered in research.md #3, chosen specifically to
avoid unneeded churn to three already-shipped features).

**Scale/Scope**: Backend — two new JPA entities + repositories, one changed entity (`User`,
internal-only), one new controller/service/DTO set, three new Flyway migrations, one changed
service (`DoctorService.onboardDoctor` — verified in research.md #3 to need **zero** code changes).
Frontend — one new page component, one new shared service, one existing component
(`AppShellComponent`) gets its menu item activated, one new route.

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Principle | Gate | Status |
|---|---|---|
| I. Spec-Driven Development | Spec approved (two clarification sessions resolved and integrated, zero open markers) before this plan | PASS |
| II. Contract-First Backend (Spring Boot) | `contracts/edit-profile-api.yaml` written before controller code; layered architecture preserved (`ProfileController` → `ProfileService` → `UserRepository`/`DoctorDetailsRepository`/`PatientDetailsRepository`); `rest-api.http` updated | PASS |
| III. Component-Driven Frontend (Angular) | New `EditProfileComponent` only renders/dispatches; all HTTP calls in a new `ProfileService`, matching the existing split | PASS |
| IV. Data Integrity & Schema Governance (PostgreSQL) | Two new tables, both FK'd to `users.id` (referential integrity enforced at the DB level); the destructive part (dropping `users.specialty`) is an explicit, separate, later migration from the additive create+backfill step, exactly as this principle requires for destructive changes | PASS |
| V. Test-First & Automated Quality Gates | `ProfileControllerIT` covers all new behavior; existing tests touching `User.getSpecialty()`/`UserResponse`/`DoctorSummaryResponse`/`DoctorService` are the regression proof and must pass with zero modification | PASS |
| VI. Simplicity, Naming Clarity & Proportionate Security | The zero-ripple `@OneToOne`-delegation design for Doctor (research.md #3) was chosen over a more "thorough" refactor of every consumer specifically because that refactor would be unneeded churn — the smaller, well-contained change satisfies the same requirement | PASS |

No violations identified. Complexity Tracking table below is empty — the two-migration split for the
destructive column drop is a direct requirement of Principle IV, not a violation needing
justification.

**Post-Phase 1 re-check**: Reviewed after Phase 1 design (data-model.md, contracts/, quickstart.md)
— no new violations. The full ripple audit (research.md #3) confirmed `ClinicAdminService`,
`ClinicService`, `PatientService`, `UserResponse`, `DoctorSummaryResponse`, and every frontend
consumer of `.specialty` need **zero** code changes — only `User.java`, `DoctorService`'s Flyway
migrations, and the two new entities/repositories are touched for the Doctor side.

## Project Structure

### Documentation (this feature)

```text
appointment-scheduler-specs/011-edit-profile-page/
├── plan.md              # This file (/speckit-plan command output)
├── research.md          # Phase 0 output (/speckit-plan command)
├── data-model.md        # Phase 1 output (/speckit-plan command)
├── quickstart.md         # Phase 1 output (/speckit-plan command)
├── contracts/
│   └── edit-profile-api.yaml   # Phase 1 output — OpenAPI delta for GET/PATCH /api/v1/me/profile
└── tasks.md             # Phase 2 output (/speckit-tasks command - NOT created by /speckit-plan)
```

### Source Code (repository root)

```text
modules/appointment-scheduler-backend/          # Java 25 + Spring Boot 3
├── src/main/resources/db/migration/
│   ├── V6__create_doctor_details_table.sql       # NEW — create table + backfill from users.specialty
│   ├── V7__drop_specialty_from_users.sql         # NEW — destructive step, separate from V6 (Principle IV)
│   └── V8__create_patient_details_table.sql      # NEW — brand new, no backfill
├── src/main/java/com/appointmentscheduler/
│   ├── model/
│   │   ├── User.java                     # CHANGED (internal only) — `specialty` column/field removed;
│   │   │                                 # replaced by a `@OneToOne` to DoctorDetails; getSpecialty()
│   │   │                                 # now delegates — every external caller unchanged
│   │   ├── DoctorDetails.java            # NEW — @Entity, user_id PK/FK, specialty
│   │   └── PatientDetails.java           # NEW — @Entity, user_id PK/FK, 3 nullable insurance fields
│   ├── repository/
│   │   ├── DoctorDetailsRepository.java  # NEW
│   │   └── PatientDetailsRepository.java # NEW
│   ├── dto/
│   │   └── ProfileDtos.java              # NEW — MyProfileResponse, UpdateMyProfileRequest,
│   │                                     # DoctorProfileDetails(Request), PatientProfileDetails(Request)
│   ├── controller/
│   │   └── ProfileController.java        # NEW — GET/PATCH /api/v1/me/profile
│   └── service/
│       └── ProfileService.java           # NEW — reads/updates the caller's own profile + role-specific details
├── src/test/java/com/appointmentscheduler/integration/
│   └── ProfileControllerIT.java          # NEW
└── rest-api.http                         # Gains GET/PATCH /me/profile sample entries

modules/appointment-scheduler-web-ui/           # Angular 21 + Angular Material
├── src/app/
│   ├── shared/
│   │   ├── models.ts                     # Gains MyProfileResponse/UpdateMyProfileRequest interfaces
│   │   └── profile/
│   │       ├── profile.service.ts        # NEW — getMyProfile()/updateMyProfile()
│   │       └── profile.service.spec.ts   # NEW
│   ├── core/
│   │   ├── edit-profile/
│   │   │   ├── edit-profile.component.ts       # NEW
│   │   │   ├── edit-profile.component.html     # NEW
│   │   │   └── edit-profile.component.spec.ts  # NEW
│   │   └── shell/
│   │       ├── app-shell.component.html  # "Edit profile" button becomes a routerLink, no longer disabled
│   │       └── app-shell.component.spec.ts     # Updated if needed
│   └── app.routes.ts                     # Gains `edit-profile` route, canMatch: [authGuard]
└── package.json                          # No change — no new dependency
```

**Structure Decision**: This is a full-stack feature touching both existing modules. The backend
gains two new entities/tables (via three migrations, per Principle IV's multi-step requirement for
the destructive one) plus the usual new controller/service/DTO trio; `User.java`'s change is
internal-only by design (research.md #3), so no other existing backend class changes. The frontend
gains one new page component under `core/` and one new shared service under `shared/`, matching
existing conventions exactly.

## Complexity Tracking

*No Constitution Check violations — this table intentionally left empty.*
