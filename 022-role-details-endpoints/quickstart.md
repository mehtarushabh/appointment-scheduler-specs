# Quickstart: Validating Role Details Endpoints

Documents how to run and check the result — design decisions live in `research.md`/`data-model.md`,
the contract in `contracts/role-details-endpoints-api.yaml`.

## Prerequisites

- Java 25 + Gradle wrapper, PostgreSQL with all migrations through `V15` already applied
- Node.js + npm
- A seeded Doctor with a specialty already saved, a seeded Patient with a personal phone already
  saved (from feature 021), a Clinic Admin able to onboard a new Doctor and a new Clinic Admin, and
  a System Admin able to register a new clinic

## Setup

```bash
cd modules/appointment-scheduler-backend
./gradlew.bat flywayMigrate
./gradlew.bat bootRun
```

```bash
cd modules/appointment-scheduler-web-ui
npm start
```

**Reminder**: stop both dev servers once validation is complete.

## Scenario 1: Migration preserves every existing account's biological sex (FR-011, SC-002)

1. Before migrating, record a Patient's saved biological sex via the pre-change API.
2. Apply `V16`/`V17`.
3. **Expected**: `GET /me/profile` for that Patient returns the identical `biologicalSex` value.
4. Repeat for a Patient who never supplied a biological sex — **expected**: still reads back `null`,
   not some other default.

## Scenario 2: A Doctor's specialty saves independently of Basic Information (FR-001)

1. As a Doctor, open Edit Profile.
2. **Expected**: Specialty appears as its own section/panel, separate from the Basic Information
   form, pre-filled with the Doctor's current specialty.
3. Change only the specialty and save it. **Expected**: the save succeeds without needing to
   resubmit name/date of birth/address, and Basic Information's own values are unaffected.
4. Reload the page. **Expected**: the new specialty still displays.

## Scenario 3: A Patient's personal phone saves independently, without disturbing other sections (FR-002)

1. As a Patient with insurance and emergency contact already saved, open Edit Profile.
2. **Expected**: Personal Phone reads back correctly (no longer part of Basic Information).
3. Change and save only Personal Phone. **Expected**: the save succeeds, and Insurance/Emergency
   Contact/Clinical History/Consents remain exactly what they were before (research.md #5's
   find-or-create-and-mutate discipline, extended to this new field).

## Scenario 4: Login no longer fetches a Patient's full detail record (SC-001)

1. As a Patient whose profile is incomplete, open the browser's network tab and log in.
2. **Expected**: exactly one request to `GET /me/profile` (not `GET /me/patient-details`)
   immediately after `GET /me` — and the "Schedule appointment" link is still correctly disabled.
3. Navigate to Edit Profile. **Expected**: `GET /me/patient-details` fires now, for the first time,
   and `GET /me/profile` does *not* fire again (served from the already-cached login-time result).

## Scenario 5: Biological Sex is required when onboarding a Doctor or Clinic Admin, never a Patient (FR-011, FR-012, SC-004)

1. As a Clinic Admin, open the "Add a new doctor" dialog. **Expected**: a required Biological Sex
   field appears alongside name/date of birth/address; the form cannot submit without it.
2. As a Clinic Admin, onboard another Clinic Admin for the same clinic. **Expected**: same
   requirement.
3. As a System Admin, register a new clinic (which creates its first Clinic Admin). **Expected**:
   same requirement on that first Clinic Admin's fields.
4. As a Clinic Admin, onboard a new Patient. **Expected**: no Biological Sex field appears anywhere
   in that flow.

## Scenario 6: Every role can view/edit their own biological sex later (FR-013)

1. As a Doctor (or Clinic Admin/System Admin) onboarded before this feature shipped (no biological
   sex on file), open Edit Profile. **Expected**: the field displays as not-yet-set, and can be set
   and saved through the same Basic Information section used for name/date of birth/address.

## Scenario 7: Clinic Admin and System Admin's own Edit Profile pages are otherwise unaffected

1. As a Clinic Admin, then as a System Admin, open Edit Profile. **Expected**: nothing new to see
   beyond Scenario 6's biological sex field — no new section, no new panel, since neither role has
   any other field yet.

## Scenario 8: Automated gates still pass

```bash
cd modules/appointment-scheduler-backend
./gradlew.bat test
```

```bash
cd modules/appointment-scheduler-web-ui
npm test
npm run stylelint
```

**Expected outcome**: every existing test that touches `User`/`PatientDetails`/`ProfileService`/
`ProfileController`/`ProfileCompletionService`/onboarding requests for Doctor/Clinic Admin still
passes, updated only where a class/path/field name changed — never where what it asserts changed.
New tests cover: the migration's data-preservation guarantee (Scenario 1), Doctor's specialty and
Patient's personal phone saving independently without disturbing other sections (Scenarios 2-3),
and Biological Sex's required-for-Doctor/Clinic-Admin-but-not-Patient split (Scenario 5).
