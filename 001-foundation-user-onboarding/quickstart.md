# Quickstart: Foundation & User Onboarding

Validates the feature end-to-end against the acceptance scenarios in spec.md, using the API
defined in `contracts/onboarding-api.yaml` and the schema in `data-model.md`.

## Prerequisites (local dev/test)

- JDK 25, the Angular CLI, and PostgreSQL already installed locally.
- A local PostgreSQL database named `appointment_scheduler` created and reachable (e.g.,
  `createdb appointment_scheduler`).

## Setup

1. Ensure the local PostgreSQL server is running and the `appointment_scheduler` database exists.
   Set `spring.datasource.url` (pointing at `appointment_scheduler`), `spring.datasource.username`,
   and `spring.datasource.password` directly in
   `modules/appointment-scheduler-backend/src/main/resources/application.yml` (research.md #13).
2. From `modules/appointment-scheduler-backend`, run the Spring Boot application via Gradle
   (`./gradlew bootRun`); Flyway applies `V1__init_schema.sql` (`clinics`, `users`,
   `clinic_patient_associations`) and then `V2__seed_default_system_admin.sql` automatically on
   startup. `V2` *is* the "direct database operation" FR-002 requires for provisioning the one
   System Admin account — it seeds exactly one, with these local dev/test credentials:
   - email: `admin@appointmentscheduler.local`
   - password: `ChangeMe123!`

   These are checked-in defaults for local development only; do not reuse them anywhere the
   database isn't strictly local/private.
3. From `modules/appointment-scheduler-web-ui`, run `ng serve` to start the Angular SPA against the
   backend's base URL.

## Scenario 0 — Log in as the seeded System Admin

`POST /api/v1/auth/login` with the credentials above — **expect `200`** with a token and
`role: SYSTEM_ADMIN`. Use this session for Scenario 1 below instead of provisioning a System Admin
by hand.

## Scenario 1 — System Admin onboards a Clinic (User Story 1)

1. Log in as the pre-provisioned System Admin: `POST /api/v1/auth/login`.
2. Submit a new Clinic with its first Clinic Admin: `POST /api/v1/clinics` (see
   `ClinicOnboardingRequest` in the contract) — **expect `201`** with the created Clinic and
   Clinic Admin.
3. Repeat step 2 with the same `firstClinicAdmin.email` — **expect `409`** (email already in use).
4. Repeat step 2 with a `registeredId` already used by another Clinic — **expect `409`**
   (Registered ID already in use).
5. `GET /api/v1/clinics` — **expect** the Clinic from step 2 in the list.
6. Log in as the newly created Clinic Admin using the password delivered by the welcome email
   (or, if email delivery is mocked/disabled in this environment, trigger
   `POST /api/v1/users/{userId}/resend-welcome-email` as the System Admin and inspect the captured
   outbound email) — **expect** successful authentication.

## Scenario 2 — Clinic Admin onboards a Doctor (User Story 2)

1. Log in as the Clinic Admin created in Scenario 1.
2. `POST /api/v1/clinics/{clinicId}/doctors` with a new email and a `specialty` — **expect `201`**.
3. Repeat with an email already used by any existing account — **expect `409`**.
4. `GET /api/v1/clinics/{clinicId}/doctors` — **expect** only this Clinic's doctors, none from
   other clinics.

## Scenario 3 — Clinic Admin onboards a Patient, including one known to another Clinic (User Story 3)

1. As the Clinic Admin from Scenario 1, `POST /api/v1/clinics/{clinicId}/patients` with a brand-new
   email — **expect `201`** (new Patient created).
2. Onboard a second Clinic (Scenario 1, steps 1–2) with a different System Admin session, then log
   in as its Clinic Admin and `POST /api/v1/clinics/{otherClinicId}/patients` using the **same**
   patient email as step 1 — **expect `200`** (existing Patient linked, not duplicated).
3. Log in as that Patient and call `GET /api/v1/me/clinics` — **expect** both clinics listed.
4. `GET /api/v1/clinics/{clinicId}/patients` as either Clinic Admin — **expect** only that Clinic's
   own patient list, not the other clinic's.

## Scenario 4 — Clinic Admin onboards another Clinic Admin (User Story 4)

1. As the Clinic Admin from Scenario 1, `POST /api/v1/clinics/{clinicId}/clinic-admins` with a new
   email — **expect `201`**.
2. Log in as the new Clinic Admin and repeat Scenario 2 or 3 — **expect** the same onboarding
   capabilities as the original Clinic Admin.

## Cross-cutting checks

- **Password change**: as any onboarded user, `PATCH /api/v1/me/password` — **expect `204`**, and
  confirm login with the old password now fails while the new password succeeds. Confirm this step
  is never required to complete login (FR-021).
- **Cross-clinic access denial**: as a Clinic Admin, attempt to `GET` another clinic's
  `/doctors` or `/patients` — **expect `403`**.
- **Email immutability**: confirm no endpoint in the contract allows changing `email` on an
  existing user.

## Out of scope for this quickstart

The polished Login Page UI (APP-2), role-specific home pages (APP-3–APP-6), and appointment
scheduling (APP-7) are separate features and are not exercised here.
