---

description: "Task list for Foundation & User Onboarding"
---

# Tasks: Foundation & User Onboarding

**Input**: Design documents from `appointment-scheduler-specs/001-foundation-user-onboarding/`

**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/onboarding-api.yaml, quickstart.md

**Tests**: Included. Constitution Principle V ("Test-First & Automated Quality Gates") is a
project-wide MUST — every backend and frontend behavior task below is preceded by a test task that
must fail before the corresponding implementation task is done.

**Organization**: Tasks are grouped by user story (from spec.md, in priority order P1→P4) so each
story can be implemented, tested, and demoed independently.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependency on an incomplete task)
- **[Story]**: Which user story this task belongs to (US1–US4); Setup/Foundational/Polish tasks
  carry no story label because they are shared across every story
- File paths are relative to the repository root; the two module roots are
  `modules/appointment-scheduler-backend/` (Spring Boot 3, Java 25, Gradle) and
  `modules/appointment-scheduler-web-ui/` (Angular 21 + Angular Material)

## Path Conventions

- Backend: `modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/{controller,service,repository,model,dto,security,common}/`, tests under `.../src/test/java/com/appointmentscheduler/{unit,integration}/`
- Frontend: `modules/appointment-scheduler-web-ui/src/app/{core,onboarding,shared}/`, `*.spec.ts` co-located with source
- These paths match the Project Structure in `plan.md`.

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Initialize both modules so feature work can begin.

- [X] T001 Initialize the Gradle (Groovy DSL)-based Spring Boot 3 / Java 25 project skeleton in `modules/appointment-scheduler-backend/` (`build.gradle`, `settings.gradle`, `src/main/java/com/appointmentscheduler/Application.java`, `src/main/resources/application.yml`)
- [X] T002 [P] Add backend dependencies to `modules/appointment-scheduler-backend/build.gradle`: Spring Web, Validation, Data JPA, Security, Mail, Flyway, PostgreSQL driver, JUnit 5, Testcontainers (PostgreSQL module)
- [X] T003 [P] Write the multi-stage backend `Dockerfile` (Gradle build stage → slim JRE runtime stage) in `modules/appointment-scheduler-backend/Dockerfile`
- [X] T004 [P] Configure the backend datasource in `modules/appointment-scheduler-backend/src/main/resources/application.yml`: point `spring.datasource.url` at the local `appointment_scheduler` PostgreSQL database, with `spring.datasource.username`/`password` set directly in the file (local dev only, per research.md #13), plus the Flyway migration location
- [X] T005 [P] Initialize the Angular 21 workspace with Angular Material and Reactive Forms in `modules/appointment-scheduler-web-ui/` (`angular.json`, base `src/app/app.config.ts`, Material theme)
- [X] T006 [P] Set up the Angular route skeleton in `modules/appointment-scheduler-web-ui/src/app/app.routes.ts`

**Checkpoint**: Both modules build and run empty shells.

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: The shared data model, auth, and cross-cutting plumbing every user story depends on.

**⚠️ CRITICAL**: No user story work can begin until this phase is complete.

- [X] T007 [P] Create the shared `Address` `@Embeddable` value type in `modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/model/Address.java` (per data-model.md "Value Object: Address")
- [X] T008 [P] Create the `User` entity (role discriminator, embedded `Address`, nullable `clinicId`/`specialty`) in `modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/model/User.java`
- [X] T009 [P] Create the `Clinic` entity (embedded `Address`, unique `registeredId`) in `modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/model/Clinic.java`
- [X] T010 [P] Create the `ClinicPatientAssociation` entity in `modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/model/ClinicPatientAssociation.java`
- [X] T011 Write Flyway migration `V1__init_schema.sql` creating `clinics`, `users` (FK to `clinics.id`, nullable), and `clinic_patient_associations` (FK to both, unique on the pair), with unique constraints on `users.email` and `clinics.registered_id`, in `modules/appointment-scheduler-backend/src/main/resources/db/migration/V1__init_schema.sql` (depends on T007–T010)
- [X] T012 [P] Create `UserRepository` in `modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/repository/UserRepository.java` (depends on T011)
- [X] T013 [P] Create `ClinicRepository` in `modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/repository/ClinicRepository.java` (depends on T011)
- [X] T014 [P] Create `ClinicPatientAssociationRepository` in `modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/repository/ClinicPatientAssociationRepository.java` (depends on T011)
- [X] T015 [P] JUnit integration test (Testcontainers) asserting `users.email` and `clinics.registered_id` uniqueness constraints reject duplicates, in `modules/appointment-scheduler-backend/src/test/java/com/appointmentscheduler/integration/SchemaConstraintsIT.java` (depends on T012, T013)
- [X] T016 JUnit integration test (Testcontainers) for `POST /api/v1/auth/login` — valid credentials succeed with a token, invalid credentials return 401 — written to fail first, in `modules/appointment-scheduler-backend/src/test/java/com/appointmentscheduler/integration/AuthControllerIT.java` (depends on T012)
- [X] T017 Configure Spring Security (BCrypt password encoder, stateless bearer-token filter chain, `/auth/login` open) in `modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/security/SecurityConfig.java`
- [X] T018 Implement `TokenService` (issue and validate signed bearer tokens) in `modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/security/TokenService.java` (depends on T017)
- [X] T019 Implement `AuthService` (validate credentials via `UserRepository` + password encoder, issue token via `TokenService`) in `modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/service/AuthService.java` (depends on T018)
- [X] T020 Implement `AuthController` (`POST /api/v1/auth/login` per `contracts/onboarding-api.yaml`) in `modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/controller/AuthController.java` — makes T016 pass (depends on T019)
- [X] T021 [P] Implement the structured error response and global exception handler (bean-validation errors, 400/403/404/409 mapping per `ErrorResponse` schema) in `modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/common/ErrorResponse.java` and `common/GlobalExceptionHandler.java`
- [X] T022 [P] Implement `WelcomeEmailService` (`JavaMailSender`-backed send + resend, best-effort — never blocks account creation per FR-020a) in `modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/service/WelcomeEmailService.java`
- [X] T023 [P] Angular unit test for the login `AuthService` (login success sets token/role state, login failure surfaces an error) — written to fail first, in `modules/appointment-scheduler-web-ui/src/app/core/auth.service.spec.ts`
- [X] T024 Implement Angular `AuthService` (login, in-memory token storage, current-user role/clinic state) in `modules/appointment-scheduler-web-ui/src/app/core/auth.service.ts` — makes T023 pass (depends on T023)
- [X] T025 [P] Implement the HTTP auth interceptor (attaches the bearer token to outgoing requests) in `modules/appointment-scheduler-web-ui/src/app/core/auth.interceptor.ts` (depends on T024)
- [X] T026 [P] Implement role-based route guards in `modules/appointment-scheduler-web-ui/src/app/core/role.guard.ts` (depends on T024)
- [X] T027 [P] Implement a minimal functional login form (email/password → `AuthService.login`) in `modules/appointment-scheduler-web-ui/src/app/core/login/login.component.ts` — intentionally minimal; the polished Login Page is feature APP-2 (depends on T024)
- [X] T028 [P] Implement the shared Angular Material `Address` form-field component (reactive form group: line 1, line 2, city, state, zip, country) in `modules/appointment-scheduler-web-ui/src/app/shared/address-form/address-form.component.ts`

**Checkpoint**: Foundation ready — auth works end-to-end, schema exists, shared building blocks exist. User story implementation can now begin.

---

## Phase 3: User Story 1 - System Admin Onboards a Clinic (Priority: P1) 🎯 MVP

**Goal**: A System Admin can onboard a new Clinic together with its first Clinic Admin in one action, see it in the clinic list, and the new Clinic Admin can log in.

**Independent Test**: Log in as System Admin, submit a new clinic + first clinic admin, verify the clinic appears in `GET /clinics`, and verify the new Clinic Admin can log in.

### Tests for User Story 1

> Write these first; they must fail before the implementation tasks below.

- [X] T029 [P] [US1] Integration test (Testcontainers) for `POST` and `GET /api/v1/clinics`: create succeeds (201, Clinic + Clinic Admin both persisted), duplicate clinic-admin email → 409, duplicate `registeredId` → 409, missing required field → 400, list returns all clinics for a System Admin, 403 for a non-System-Admin caller — in `modules/appointment-scheduler-backend/src/test/java/com/appointmentscheduler/integration/ClinicControllerIT.java`

### Implementation for User Story 1

- [X] T030 [US1] Implement `ClinicOnboardingRequest`/`ClinicResponse` DTOs and mapping matching `contracts/onboarding-api.yaml` in `modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/dto/ClinicDtos.java` (depends on T029)
- [X] T031 [US1] Implement `ClinicService.onboardClinic` — transactionally creates the Clinic and its first `CLINIC_ADMIN` User, enforces email and `registeredId` uniqueness, triggers the welcome email (FR-016, FR-018a) — in `modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/service/ClinicService.java` (depends on T030, T012, T013, T022)
- [X] T032 [US1] Implement `ClinicService.listClinics` in the same file (depends on T031)
- [X] T033 [US1] Implement `ClinicController` (`POST`/`GET /api/v1/clinics`, System-Admin-only authorization) in `modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/controller/ClinicController.java` — makes T029 pass (depends on T031, T032)
- [X] T034 [P] [US1] Implement Angular `ClinicOnboardingService` (create clinic, list clinics) in `modules/appointment-scheduler-web-ui/src/app/onboarding/clinic-onboarding/clinic-onboarding.service.ts`
- [X] T035 [US1] Implement `ClinicOnboardingFormComponent` (clinic fields + shared `Address` form + first Clinic Admin fields) in `modules/appointment-scheduler-web-ui/src/app/onboarding/clinic-onboarding/clinic-onboarding-form.component.ts` (depends on T034, T028)
- [X] T036 [US1] Implement `ClinicListComponent` (System Admin's table of onboarded clinics) in `modules/appointment-scheduler-web-ui/src/app/onboarding/clinic-onboarding/clinic-list.component.ts` (depends on T034)
- [X] T037 [P] [US1] Angular unit tests for `ClinicOnboardingService` and `ClinicOnboardingFormComponent` in `modules/appointment-scheduler-web-ui/src/app/onboarding/clinic-onboarding/*.spec.ts` (depends on T035, T036)

**Checkpoint**: User Story 1 is fully functional and independently testable/demoable.

---

## Phase 4: User Story 2 - Clinic Admin Onboards a Doctor (Priority: P2)

**Goal**: A Clinic Admin can onboard a Doctor into their own clinic.

**Independent Test**: Log in as the Clinic Admin from US1, submit a new doctor, verify it appears in that clinic's doctor list and can log in; verify doctors from other clinics are never visible.

### Tests for User Story 2

- [X] T038 [P] [US2] Integration test (Testcontainers) for `POST`/`GET /api/v1/clinics/{clinicId}/doctors`: create succeeds with `specialty` (201), duplicate email → 409, missing `specialty` → 400, list scoped to own clinic only, 403 for a Clinic Admin of a different clinic — in `modules/appointment-scheduler-backend/src/test/java/com/appointmentscheduler/integration/DoctorControllerIT.java`

### Implementation for User Story 2

- [X] T039 [US2] Implement `DoctorOnboardingRequest`/`UserResponse` DTO mapping (including `specialty`) in `modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/dto/DoctorDtos.java` (depends on T038)
- [X] T040 [US2] Implement `DoctorService` (`onboardDoctor` scoped to the caller's clinic, `listDoctorsForClinic`) in `modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/service/DoctorService.java` (depends on T039, T012, T022)
- [X] T041 [US2] Implement `DoctorController` (`POST`/`GET /api/v1/clinics/{clinicId}/doctors`, enforcing the caller is that clinic's Clinic Admin) in `modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/controller/DoctorController.java` — makes T038 pass (depends on T040)
- [X] T042 [P] [US2] Implement Angular `DoctorOnboardingService` in `modules/appointment-scheduler-web-ui/src/app/onboarding/doctor-onboarding/doctor-onboarding.service.ts`
- [X] T043 [US2] Implement `DoctorOnboardingFormComponent` (including `specialty` field) in `modules/appointment-scheduler-web-ui/src/app/onboarding/doctor-onboarding/doctor-onboarding-form.component.ts` (depends on T042, T028)
- [X] T044 [US2] Implement `DoctorListComponent` in `modules/appointment-scheduler-web-ui/src/app/onboarding/doctor-onboarding/doctor-list.component.ts` (depends on T042)
- [X] T045 [P] [US2] Angular unit tests for `DoctorOnboardingService` and `DoctorOnboardingFormComponent` in `modules/appointment-scheduler-web-ui/src/app/onboarding/doctor-onboarding/*.spec.ts` (depends on T043, T044)

**Checkpoint**: User Stories 1 and 2 both work independently.

---

## Phase 5: User Story 3 - Clinic Admin Onboards a Patient, Including Patients Known to Other Clinics (Priority: P3)

**Goal**: A Clinic Admin can onboard a Patient; if that Patient's email already exists, the existing Patient is linked to this clinic instead of duplicated, and the Patient can see every clinic they belong to.

**Independent Test**: Onboard a new patient in one clinic; onboard the same email as a patient in a second clinic and confirm it links the existing Patient (no duplicate); log in as that Patient and confirm both clinics are listed; confirm each Clinic Admin sees only their own clinic's patients.

### Tests for User Story 3

- [X] T046 [P] [US3] Integration test (Testcontainers) for `POST`/`GET /api/v1/clinics/{clinicId}/patients` and `GET /api/v1/me/clinics`: new-email onboarding creates a Patient (201), existing-Patient-email onboarding links without duplicating (200, single User row), email belonging to a non-Patient role → 409, list scoped to own clinic, a Patient's `/me/clinics` returns every clinic they're linked to — in `modules/appointment-scheduler-backend/src/test/java/com/appointmentscheduler/integration/PatientControllerIT.java`

### Implementation for User Story 3

- [X] T047 [US3] Implement `PatientOnboardingRequest`/`UserResponse` DTO mapping in `modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/dto/PatientDtos.java` (depends on T046)
- [X] T048 [US3] Implement `PatientService.onboardOrLinkPatient` — match an existing `PATIENT` by email via `UserRepository`, create a `ClinicPatientAssociation` if matched, else create a new `PATIENT` User + association; reject if the email belongs to a non-Patient role (FR-007, FR-008) — in `modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/service/PatientService.java` (depends on T047, T012, T014, T022)
- [X] T049 [US3] Implement `PatientService.listPatientsForClinic` and `listClinicsForPatient` in the same file (depends on T048)
- [X] T050 [US3] Implement `PatientController` (`POST`/`GET /api/v1/clinics/{clinicId}/patients`, `GET /api/v1/me/clinics`) in `modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/controller/PatientController.java` — makes T046 pass (depends on T048, T049)
- [X] T051 [P] [US3] Implement Angular `PatientOnboardingService` (onboard/link patient, list patients, "my clinics" for a Patient) in `modules/appointment-scheduler-web-ui/src/app/onboarding/patient-onboarding/patient-onboarding.service.ts`
- [X] T052 [US3] Implement `PatientOnboardingFormComponent` in `modules/appointment-scheduler-web-ui/src/app/onboarding/patient-onboarding/patient-onboarding-form.component.ts` (depends on T051, T028)
- [X] T053 [US3] Implement `PatientListComponent` in `modules/appointment-scheduler-web-ui/src/app/onboarding/patient-onboarding/patient-list.component.ts` (depends on T051)
- [X] T054 [US3] Implement a minimal "My Clinics" view for a logged-in Patient in `modules/appointment-scheduler-web-ui/src/app/onboarding/patient-onboarding/my-clinics.component.ts` — intentionally minimal; the polished Patient home page is feature APP-6 (depends on T051)
- [X] T055 [P] [US3] Angular unit tests for `PatientOnboardingService`, `PatientOnboardingFormComponent`, `PatientListComponent`, and `MyClinicsComponent` in `modules/appointment-scheduler-web-ui/src/app/onboarding/patient-onboarding/*.spec.ts` (depends on T052, T053, T054)

**Checkpoint**: User Stories 1, 2, and 3 all work independently.

---

## Phase 6: User Story 4 - Clinic Admin Onboards Another Clinic Admin (Priority: P4)

**Goal**: A Clinic Admin can onboard another Clinic Admin for their own clinic, with the same onboarding capabilities.

**Independent Test**: Log in as the Clinic Admin from US1, onboard a second Clinic Admin, log in as them, and confirm they can perform the same onboarding actions (US2/US3) for the same clinic.

### Tests for User Story 4

- [X] T056 [P] [US4] Integration test (Testcontainers) for `POST /api/v1/clinics/{clinicId}/clinic-admins`: create succeeds (201), duplicate email → 409, missing required field → 400, 403 for a Clinic Admin of a different clinic — in `modules/appointment-scheduler-backend/src/test/java/com/appointmentscheduler/integration/ClinicAdminControllerIT.java`

### Implementation for User Story 4

- [X] T057 [US4] Implement `ClinicAdminService.onboardClinicAdmin` (scoped to the caller's clinic) in `modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/service/ClinicAdminService.java` (depends on T056, T012, T022)
- [X] T058 [US4] Implement `ClinicAdminController` (`POST /api/v1/clinics/{clinicId}/clinic-admins`) in `modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/controller/ClinicAdminController.java` — makes T056 pass (depends on T057)
- [X] T059 [P] [US4] Implement Angular `ClinicAdminOnboardingService` in `modules/appointment-scheduler-web-ui/src/app/onboarding/clinic-admin-onboarding/clinic-admin-onboarding.service.ts`
- [X] T060 [US4] Implement `ClinicAdminOnboardingFormComponent` in `modules/appointment-scheduler-web-ui/src/app/onboarding/clinic-admin-onboarding/clinic-admin-onboarding-form.component.ts` (depends on T059, T028)
- [X] T061 [P] [US4] Angular unit tests for `ClinicAdminOnboardingService` and `ClinicAdminOnboardingFormComponent` in `modules/appointment-scheduler-web-ui/src/app/onboarding/clinic-admin-onboarding/*.spec.ts` (depends on T060)

**Checkpoint**: All four user stories are independently functional.

---

## Phase 7: Polish & Cross-Cutting Concerns

**Purpose**: Capabilities and checks that span every user story rather than belonging to one.

- [X] T062 [P] Integration test (Testcontainers) for `PATCH /api/v1/me/password`: change succeeds (204), old password stops working, wrong current password → 400, and confirm no login path ever forces this change (FR-021) — in `modules/appointment-scheduler-backend/src/test/java/com/appointmentscheduler/integration/PasswordControllerIT.java`
- [X] T063 Implement `PATCH /api/v1/me/password` (`PasswordController` + `AuthService.changePassword`) in `modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/controller/PasswordController.java` — makes T062 pass (depends on T062, T019)
- [X] T064 [P] Integration test (Testcontainers) for `POST /api/v1/users/{userId}/resend-welcome-email`: an authorized clinic-scoped admin can trigger a resend (202), an unauthorized caller gets 403, an unknown user gets 404 (FR-020a) — in `modules/appointment-scheduler-backend/src/test/java/com/appointmentscheduler/integration/ResendWelcomeEmailControllerIT.java`
- [X] T065 Implement `POST /api/v1/users/{userId}/resend-welcome-email` in `modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/controller/ResendWelcomeEmailController.java`, reusing `WelcomeEmailService` — makes T064 pass (depends on T064, T022)
- [X] T066 [P] Implement a minimal Angular password-change form (`PATCH /me/password`) in `modules/appointment-scheduler-web-ui/src/app/core/change-password/change-password.component.ts`
- [X] T067 [P] Integration test (Testcontainers) verifying cross-clinic access is denied end-to-end across the doctor, patient, and clinic-admin list/create endpoints (SC-005) in `modules/appointment-scheduler-backend/src/test/java/com/appointmentscheduler/integration/CrossClinicAccessIT.java`
- [X] T068 [P] Integration test (Testcontainers) verifying Clinic onboarding is all-or-nothing — a simulated failure after the Clinic insert leaves no orphaned Clinic without its Clinic Admin (FR-016) — in `modules/appointment-scheduler-backend/src/test/java/com/appointmentscheduler/integration/ClinicOnboardingAtomicityIT.java`
- [X] T069 Run the `quickstart.md` validation walkthrough end-to-end against a local environment and record the results
- [X] T070 Seed the one required System Admin account (FR-002) via a Flyway migration, so it's created automatically the moment the schema is created — in `modules/appointment-scheduler-backend/src/main/resources/db/migration/V2__seed_default_system_admin.sql` (depends on T011; added post-hoc at explicit user request)

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies — start immediately.
- **Foundational (Phase 2)**: Depends on Setup — BLOCKS all user stories.
- **User Stories (Phase 3–6)**: All depend on Foundational completion. Once it's done, stories can
  proceed in parallel (if staffed) or sequentially in priority order (P1 → P2 → P3 → P4).
- **Polish (Phase 7)**: Depends on all four user stories being complete (T065's authorization logic
  in particular reads clinic/patient relationships established by US2–US4).

### User Story Dependencies

- **US1 (P1)**: No dependency on other stories — this is the MVP.
- **US2 (P2)**: Independently testable; assumes a Clinic + Clinic Admin exist (produced by US1 in
  practice, but the story's own tests seed that data directly rather than depending on US1's code).
- **US3 (P3)**: Same independence pattern as US2; its cross-clinic-linking scenario needs two
  clinics, seeded directly by its own tests.
- **US4 (P4)**: Same independence pattern as US2/US3.

### Within Each User Story

- Integration test(s) are written first and must fail before implementation begins.
- DTOs before services; services before controllers (controller makes the test pass last).
- Backend endpoint complete before its corresponding Angular service/components.
- Story is complete (and the checkpoint reached) before moving to the next priority.

### Parallel Opportunities

- All [P]-marked Setup tasks (T002–T006) run in parallel.
- Within Foundational, the four entity tasks (T007–T010) run in parallel; the three repository
  tasks (T012–T014) run in parallel once T011 lands; frontend foundational tasks (T023, T025–T028)
  run in parallel once T024 lands.
- Once Foundational is done, US1–US4 can be staffed and worked in parallel.
- Within each story, the backend integration test and the Angular service task are typically the
  two parallel entry points; DTO → service → controller stays sequential (same-file dependencies).

---

## Parallel Example: User Story 1

```bash
# Backend test and frontend service can start together — no shared files:
Task: "Integration test for POST/GET /api/v1/clinics in .../integration/ClinicControllerIT.java"
Task: "Angular ClinicOnboardingService in .../clinic-onboarding/clinic-onboarding.service.ts"

# Once the backend test exists, DTO → service → controller proceed sequentially (same package),
# while the Angular form/list components (which depend on the shared Address component, T028,
# already done in Foundational) can be built in parallel with backend work:
Task: "ClinicOnboardingFormComponent in .../clinic-onboarding/clinic-onboarding-form.component.ts"
Task: "ClinicListComponent in .../clinic-onboarding/clinic-list.component.ts"
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete Phase 1: Setup.
2. Complete Phase 2: Foundational (blocks everything — includes auth, which every story needs).
3. Complete Phase 3: User Story 1.
4. **STOP and VALIDATE**: run the US1 section of `quickstart.md` independently.
5. Deploy/demo if ready (Docker image → ECS; frontend build → S3/CloudFront).

### Incremental Delivery

1. Setup + Foundational → foundation ready (schema, auth, shared Address component all exist).
2. Add US1 → validate → demo (MVP).
3. Add US2 → validate → demo.
4. Add US3 → validate → demo (the multi-clinic patient-linking scenario is the trickiest part —
   validate it explicitly against `quickstart.md` Scenario 3).
5. Add US4 → validate → demo.
6. Phase 7 Polish → run the full `quickstart.md` walkthrough end-to-end.

### Parallel Team Strategy

1. Team completes Setup + Foundational together (Foundational is the critical path — it includes
   shared auth and the shared Address component every story's forms need).
2. Once Foundational is done: Developer A takes US1, Developer B takes US2, Developer C takes US3,
   Developer D takes US4 — each independently testable per its Independent Test above.
3. Regroup for Phase 7 Polish once all four stories are merged.

---

## Notes

- [P] tasks touch different files with no unfinished dependency between them.
- [Story] labels (US1–US4) exist only on Phase 3–6 tasks, for traceability back to spec.md.
- Every user story is independently completable and testable — none requires another story's code
  to be merged first, only Foundational.
- Integration tests must fail before their corresponding implementation task is done (Constitution
  Principle V).
- Commit after each task or logical group.
- Stop at any checkpoint to validate a story independently before continuing.
- The polished Login Page (APP-2), role-specific home pages (APP-3–APP-6), and appointment
  scheduling (APP-7) are separate features; T027 and T054 exist only to make US1–US4 testable now
  and are intentionally minimal.
