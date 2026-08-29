# Quickstart: Validating User Data Restructuring

A repeatable, manual validation checklist. It does not duplicate the design decisions in
`research.md`/`data-model.md` or the contract in `contracts/user-data-restructuring-api.yaml` — it
only documents how to run and check the result. This feature has no new end-user-facing behavior,
so every scenario below is a "confirm nothing changed" check, not a "confirm a new capability
works" one.

## Prerequisites

- Java 25 + Gradle wrapper, PostgreSQL with all migrations through `V13` already applied, and the
  bulk-seeded test data (so real, pre-existing Patient records with a real mix of
  complete/incomplete sections exist to migrate)
- Node.js + npm
- A seeded Patient with insurance, emergency contact, *and* clinical history already saved, a
  second seeded Patient with only *some* of those sections saved (e.g., insurance only), a seeded
  Clinic Admin, and a seeded Doctor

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

## Scenario 1: Migration preserves every existing Patient's data — the core risk (FR-006, SC-001)

1. Before migrating, record (via a direct query or the pre-change API) a Patient's saved
   insurance, emergency contact, clinical history, biological sex, and personal phone.
2. Apply `V14`/`V15`.
3. **Expected**: every one of those values, read back through the new `GET /me/patient-details`
   and `GET /me/profile`, is identical to what was recorded in step 1.
4. Repeat for the second seeded Patient (partial data) — **expected**: the sections that were
   never saved still read back as not-yet-saved (their fields `null`, not some other default),
   exactly as before; the section that *was* saved is unaffected.

## Scenario 2: Saving one section never clobbers another — the highest-risk behavior (research.md #4)

1. As a Patient with insurance already saved but no emergency contact yet, open Edit Profile and
   save the Emergency Contact section.
2. **Expected**: Emergency Contact now shows as saved *and* Insurance's previously-saved values are
   completely unaffected — re-open the Insurance section and confirm every field is exactly what
   it was before step 1.
3. Repeat in the other direction: save Insurance on a Patient who already has Emergency Contact
   saved, and confirm Emergency Contact is untouched.

## Scenario 3: Basic Information still shows biological sex/personal phone (Clarifications, FR-012)

1. As a Patient, open Edit Profile → Basic Information.
2. **Expected**: biological sex and personal phone still appear in this section, in the same place
   as before this feature — not moved to a different section, not missing.
3. Change one of them and save. **Expected**: the save succeeds through the same endpoint as
   before, with no visible difference in behavior.

## Scenario 4: The Doctors table's expanded row still shows everything (research.md #5, FR-008)

1. As a Clinic Admin, open the Doctors list and expand a row.
2. **Expected**: email, date of birth, specialty, and address all still display, exactly as
   before — now sourced from the new per-doctor detail endpoint instead of the list response
   itself.
3. Using the network tab, confirm the list request's response no longer contains those fields, and
   a separate request fires only when the row is expanded (not before).

## Scenario 5: The Patients table (both the Clinic Admin's and the Doctor's own) is unaffected (FR-008)

1. As a Clinic Admin, then as a Doctor, open the Patients list and expand a row.
2. **Expected**: exactly the same behavior as before this feature — this list already fetched
   detail lazily on expand, so nothing about the expand behavior itself changes, only the initial
   list response's size.

## Scenario 6: Every other role is completely unaffected (Edge Cases)

1. As a Doctor and as a Clinic Admin, open Edit Profile and confirm Basic Information reads/saves
   exactly as before.
2. As a System Admin, confirm the same.

## Scenario 7: Automated gates still pass

```bash
cd modules/appointment-scheduler-backend
./gradlew.bat test
```

```bash
cd modules/appointment-scheduler-web-ui
npm test
npm run stylelint
```

**Expected outcome**: every existing test that touches `PatientDetails`/`EmergencyContact`/
`ClinicalHistorySummary`/`ProfileService`/`ProfileCompletionService`/`ProfileController`/
`MeController` still passes, updated only where a class/path/field name changed — never where what
it asserts changed (SC-002). New tests cover: the migration's data-preservation guarantee
(Scenario 1), the no-section-clobbers-another guarantee (Scenario 2), and the new
per-doctor-detail endpoint.
