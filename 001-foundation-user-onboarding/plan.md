# Implementation Plan: Foundation & User Onboarding

**Branch**: `001-foundation-user-onboarding` | **Date**: 2026-08-18 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `appointment-scheduler-specs/001-foundation-user-onboarding/spec.md`

## Summary

Establish the appointment scheduler's foundational user/role/clinic model and the onboarding
hierarchy that everything else depends on: a System Admin onboards a Clinic together with its
first Clinic Admin; a Clinic Admin then onboards Doctors, Patients, and additional Clinic Admins
for that same Clinic. Patients are matched by email across Clinics so the same person is linked
to multiple Clinics rather than duplicated. Technical approach: a contract-first Spring Boot 3
(Java 25) REST API backed by PostgreSQL implements the domain model, password-based authentication,
and the four onboarding flows; an Angular 21 + Angular Material single-page application provides
role-scoped onboarding forms and lists that consume that API, enforcing clinic-scoped data
isolation on both tiers.

## Technical Context

**Language/Version**: Java 25 (backend, Spring Boot 3); TypeScript 5.x in Angular strict mode (frontend, Angular 21)

**Primary Dependencies**: Spring Boot 3 Web, Validation, Data JPA, Security, and Mail starters; Flyway (schema migrations); Gradle (Groovy DSL) for backend dependency and build management; Angular 21 with Angular Material and Reactive Forms

**Storage**: PostgreSQL (sole system of record per Constitution Principle IV), managed by forward-only Flyway migrations. For local dev/test, connects to an already-installed local PostgreSQL instance, database `appointment_scheduler`, with the connection URL/username/password set directly in `modules/appointment-scheduler-backend/src/main/resources/application.yml` (research.md #13).

**Testing**: JUnit 5 + Spring Boot Test, with Testcontainers PostgreSQL for repository/controller integration tests, on the backend (run via Gradle's `test` task); the Angular CLI's default component/service test runner for the pinned Angular 21 toolchain, on the frontend

**Target Platform**: Backend packaged as a Docker image (built by the Gradle build) and deployed to AWS ECS; frontend built as static assets (`ng build`) and served from an S3 bucket behind CloudFront — no frontend server process. For local dev/test, JDK 25, the Angular CLI, and PostgreSQL are already installed on the developer machine and run directly (no container needed for local dev; Docker is only exercised for the ECS-bound build in this feature).

**Project Type**: web (frontend + backend) — matches Option 2 in Project Structure below

**Performance Goals**: No feature-specific throughput/latency target beyond ordinary interactive web-app responsiveness; onboarding actions must complete within the time budgets in Success Criteria SC-001/SC-002. Not a high-throughput or real-time feature.

**Constraints**: Constitution Principle VI (simple, uncomplicated code; camelCase with full-word identifiers; proportionate — not excessive — security); mandatory clinic-scoped data isolation (spec FR-010, FR-015, SC-005); every email address unique and immutable system-wide (FR-009, FR-022)

**Scale/Scope**: At least 100 independent Clinics, each with its own Clinic Admins, Doctors, and Patients (SC-006); 4 onboarding flows (Clinic+first Clinic Admin, Doctor, Patient, additional Clinic Admin) plus the minimum authentication needed to exercise them

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Principle | Gate | Status |
|---|---|---|
| I. Spec-Driven Development | Spec approved (with clarifications resolved) before this plan; plan precedes implementation | PASS |
| II. Contract-First Backend (Spring Boot) | OpenAPI contract authored in Phase 1 (`contracts/onboarding-api.yaml`) before any controller code; controller → service → repository layering planned per domain; structured error-response format planned | PASS |
| Technology Stack Requirements (Backend build/packaging, added in constitution v1.2.0) | Gradle (Groovy DSL) is the backend build tool; backend ships as a Docker image deployed to AWS ECS (research.md #10–#11) | PASS |
| III. Component-Driven Frontend (Angular) | Onboarding UI built as small, focused Angular components per flow, backed by dedicated services (no `HttpClient` in components); a single state pattern (Angular services + RxJS/signals) chosen, no ad hoc cross-component state | PASS |
| IV. Data Integrity & Schema Governance (PostgreSQL) | PostgreSQL is the only store; schema defined via Flyway migrations (Phase 1 `data-model.md`); foreign keys enforce Clinic↔User and Clinic↔Patient relationships; no destructive migrations in this feature (create-only) | PASS |
| V. Test-First & Automated Quality Gates | JUnit unit tests (services) and integration tests (controllers/repositories via Testcontainers) required before merge; Angular component/service tests required before merge; `/speckit-tasks` will sequence tests ahead of implementation | PASS |
| VI. Simplicity, Naming Clarity & Proportionate Security | Single `users` table with a role discriminator instead of per-role tables, and a shared `Address` value type embedded (not a separate joined table) on both `users` and `clinics` (see research.md); auth kept to password + hashed credentials and session/token fundamentals — no elaborate threat detection or extra defense-in-depth layers, consistent with the constitution's explicit low-threat-profile assessment; camelCase/full-word naming applied throughout | PASS |

No violations identified. Complexity Tracking table below is empty.

**Post-Phase 1 re-check**: The table above reflects the design as finalized in `research.md`,
`data-model.md`, `contracts/onboarding-api.yaml`, and `quickstart.md`. Re-reviewed after Phase 1 —
no new violations were introduced (single-table user model, Testcontainers-based integration
tests, and contract-first OpenAPI all remain consistent with Principles II, IV, V, and VI).

## Project Structure

### Documentation (this feature)

```text
appointment-scheduler-specs/001-foundation-user-onboarding/
├── plan.md              # This file (/speckit-plan command output)
├── research.md          # Phase 0 output (/speckit-plan command)
├── data-model.md        # Phase 1 output (/speckit-plan command)
├── quickstart.md        # Phase 1 output (/speckit-plan command)
├── contracts/           # Phase 1 output (/speckit-plan command)
│   └── onboarding-api.yaml
└── tasks.md             # Phase 2 output (/speckit-tasks command - NOT created by /speckit-plan)
```

### Source Code (repository root)

```text
modules/appointment-scheduler-backend/         # Spring Boot 3 / Java 25 REST API
├── build.gradle           # Gradle (Groovy DSL) build/dependency management
├── settings.gradle
├── Dockerfile             # Multi-stage build → image deployed to AWS ECS
├── src/main/java/com/appointmentscheduler/
│   ├── controller/       # AuthController, ClinicController, DoctorController,
│   │                     # PatientController, ClinicAdminController
│   ├── service/          # AuthService, ClinicService, DoctorService, PatientService,
│   │                     # ClinicAdminService, WelcomeEmailService
│   ├── repository/       # ClinicRepository, UserRepository, ClinicPatientAssociationRepository
│   ├── model/            # Clinic, User (role discriminator), ClinicPatientAssociation,
│   │                     # Address (shared @Embeddable, used by both Clinic and User)
│   ├── dto/               # Request/response DTOs matching contracts/onboarding-api.yaml
│   ├── security/          # Spring Security config, password hashing, auth token handling
│   └── common/            # Structured error response, bean-validation error mapping
├── src/main/resources/
│   ├── db/migration/      # Flyway V1__init_schema.sql, ...
│   └── application.yml
└── src/test/java/com/appointmentscheduler/
    ├── unit/               # JUnit service-level tests
    └── integration/        # JUnit controller/repository tests (Testcontainers PostgreSQL)

modules/appointment-scheduler-web-ui/          # Angular 21 + Angular Material SPA
├── src/app/
│   ├── core/               # AuthService, HTTP auth interceptor, role route guards
│   ├── onboarding/
│   │   ├── clinic-onboarding/         # System Admin: onboard clinic + first clinic admin
│   │   ├── doctor-onboarding/         # Clinic Admin: onboard doctor
│   │   ├── patient-onboarding/        # Clinic Admin: onboard/link patient
│   │   └── clinic-admin-onboarding/   # Clinic Admin: onboard additional clinic admin
│   ├── shared/              # Shared Angular Material form building blocks
│   └── app.routes.ts
└── src/app/**/*.spec.ts     # Component/service tests, co-located with their source

# `ng build` output (dist/) is uploaded to an S3 bucket and served via CloudFront — no
# frontend Dockerfile or server process is part of this feature.
```

**Structure Decision**: Web application (Option 2), realized in the two existing repositories
`modules/appointment-scheduler-backend` (Spring Boot 3 / Java 25 REST API) and
`modules/appointment-scheduler-web-ui` (Angular 21 + Angular Material SPA), as laid out above.
The backend is packaged by layer (`controller/service/repository/model`) per Constitution
Principle II rather than by feature module, since a single layer-per-package split is the simplest
structure that still keeps controllers thin and business logic in services. Authentication
(login endpoint, password hashing, token issuance, and the Angular `AuthService`/route guards) is
built here because the onboarding user stories require an authenticated System Admin/Clinic Admin
to exercise them — but the polished login *page* UI is intentionally left minimal and will be
completed by feature APP-2, which owns that screen's design. The backend builds with Gradle and
ships as a Docker image for AWS ECS; the frontend builds to static files for S3/CloudFront and
carries no Dockerfile of its own, since it has no server process to containerize. Provisioning the
ECS service, S3 bucket, and CloudFront distribution themselves (Terraform/CDK or equivalent IaC)
is deployment infrastructure outside this feature's application code and is not produced here —
only the `Dockerfile` that makes the backend deployable to that infrastructure is in scope.

## Complexity Tracking

*No Constitution Check violations — this table intentionally left empty.*
