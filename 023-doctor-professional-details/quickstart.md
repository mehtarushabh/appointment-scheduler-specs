# Quickstart: Validating Doctor Professional Details

Documents how to run and check the result — design decisions live in `research.md`/`data-model.md`,
the contract delta in `contracts/doctor-details-api.yaml`.

## Prerequisites

- Java 25 + Gradle wrapper, PostgreSQL with all migrations through `V17` already applied
- Node.js + npm
- A seeded Doctor account (with or without a specialty already saved)

## Setup

```bash
cd modules/appointment-scheduler-backend
./gradlew.bat bootRun
```

```bash
cd modules/appointment-scheduler-web-ui
npm start
```

Flyway applies `V18` automatically on `bootRun` startup — no separate migration step.

**Reminder**: stop both dev servers once validation is complete.

## Scenario 1: A Doctor adds all three fields for the first time (FR-001, FR-002, SC-001)

1. As a Doctor who has never set Professional Bio, NPI Number, or State License Number, open Edit
   Profile.
2. **Expected**: the professional-details panel (below Basic Information) shows Specialty
   alongside three new, empty fields.
3. Enter a Professional Bio, a 10-digit NPI Number, and a State License Number, then save.
4. **Expected**: the save succeeds; reloading the page shows all four values, including the
   pre-existing Specialty, unchanged.

## Scenario 2: Updating one field leaves the other three untouched (FR-002, SC-004, Acceptance Scenario 3)

1. As a Doctor with a Professional Bio and State License Number already saved (Scenario 1), open
   Edit Profile.
2. Change only the NPI Number and save.
3. **Expected**: the save succeeds, and the Professional Bio and State License Number both still
   show their original values — neither was cleared or altered.

## Scenario 3: NPI Number format is enforced (FR-005, SC-002)

1. As a Doctor, enter an NPI Number that is not exactly 10 digits (e.g., 9 digits, or containing a
   letter).
2. **Expected**: the save is rejected with a validation message explaining the required format;
   nothing already saved is altered.

## Scenario 4: Professional Bio and State License Number length limits are enforced (FR-006, FR-007)

1. As a Doctor, enter a Professional Bio over 2000 characters (or a State License Number over 50
   characters).
2. **Expected**: the save is rejected with a validation message; nothing already saved is altered.

## Scenario 5: All three fields are genuinely optional (FR-003, SC-003)

1. As a newly onboarded Doctor who has never touched the professional-details panel, use every
   other part of the application — log in, appear in the Clinic Admin's doctor list, be booked for
   an appointment by a Patient.
2. **Expected**: nothing is degraded or blocked by the three fields being blank. Doctor onboarding
   itself (the form a Clinic Admin/System Admin fills in) shows no Professional Bio, NPI Number, or
   State License Number field at all (FR-004).

## Scenario 6: Nobody but the Doctor themselves sees these fields (FR-009)

1. As a Patient, open the doctor-selection list used when booking an appointment.
2. **Expected**: no Professional Bio, NPI Number, or State License Number appears anywhere in that
   flow (only name and Specialty, unchanged from today).
3. As a Clinic Admin, open the doctor roster for your clinic.
4. **Expected**: same — none of the three new fields appear there either.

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

**Expected outcome**: every existing test that touches `DoctorDetails`, `DoctorDetailsDtos`,
`DoctorDetailsService`, or the renamed `ProfessionalDetailsSectionComponent` still passes, updated
only where a class/selector/file name changed (the rename) or a shape genuinely grew (the three
new fields) — never where what it asserts changed. New tests cover Scenarios 1-6 above.
