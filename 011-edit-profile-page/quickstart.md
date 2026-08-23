# Quickstart: Validating the Edit Profile Page

This guide is a repeatable, manual validation checklist for confirming the Edit Profile page works
end-to-end for every role. It does not duplicate the design decisions in `research.md`/
`data-model.md` or the contract in `contracts/edit-profile-api.yaml` — it only documents how to run
and check the result.

## Prerequisites

- Java 25 + Gradle wrapper (`./gradlew.bat`), matching `modules/appointment-scheduler-backend`
- Node.js + npm, matching `modules/appointment-scheduler-web-ui/package.json`'s `packageManager`
- PostgreSQL running locally with the existing dev database/migrations applied
- At least one seeded login for each role: System Admin, Clinic Admin, Doctor, Patient

## Setup

```bash
cd modules/appointment-scheduler-backend
./gradlew.bat bootRun
```

```bash
cd modules/appointment-scheduler-web-ui
npm install
npm start
```

**Reminder**: stop both dev servers once validation is complete — do not leave them running in the
background, per the project's Development Workflow & Quality Gates.

## Scenario 1: Every role can reach and use Edit Profile (SC-001)

For each of System Admin, Clinic Admin, Doctor, and Patient:

1. Log in, open the account (user name) menu in the top-right.
2. **Expected**: "Edit profile" is now a clickable link (no longer disabled) and navigates to the
   Edit Profile page.
3. **Expected**: the page loads pre-filled with that user's own current first name, last name, date
   of birth, and address; email is visible but not editable.
4. For the Doctor session specifically: **expected** a specialty field is also shown, pre-filled
   with their current specialty (now sourced from the new `doctor_details` table — see Scenario 8).
   For every other role: **expected** no specialty field appears.
5. For the Patient session specifically: **expected** three insurance fields (insurance name, group
   ID, member ID) are also shown — empty if never saved before, pre-filled if previously saved. For
   every other role: **expected** none of these three fields appear.

## Scenario 2: Saving a change persists it (SC-002)

1. From any role's Edit Profile page, change the last name and save.
2. **Expected**: a clear success confirmation appears.
3. Reload the page (or navigate away and back to Edit Profile).
4. **Expected**: the new last name is still there.
5. Check somewhere else the name is displayed (e.g., the shell's top-right user name for a name
   change, or the Doctors list for a Doctor's own name if visible to a Clinic Admin) and confirm it
   reflects the update.

## Scenario 3: Validation blocks invalid submissions (SC-003)

1. Clear the first name field entirely and attempt to save.
2. **Expected**: an inline validation error appears; the save does not go through.
3. As a Doctor, clear the specialty field and attempt to save.
4. **Expected**: an inline validation error appears specifically for specialty; the save does not
   go through.
5. As a non-Doctor role, confirm there is no specialty field to clear in the first place (already
   covered by Scenario 1, but worth reconfirming here).
6. As a Patient, leave all three insurance fields blank (or clear them if previously filled) and
   save.
7. **Expected**: the save succeeds with no validation error (SC-006) — insurance fields are always
   optional.

## Scenario 4: A failed save doesn't lose entered data (FR-009)

1. Change several fields (e.g., stop the backend momentarily, or use browser dev tools to force the
   PATCH request to fail).
2. Attempt to save.
3. **Expected**: a clear error message appears, and every field the user changed still shows their
   entered values (nothing is reset or cleared).

## Scenario 5: The page matches the app's shared visual style (SC-004)

Compare the Edit Profile page side-by-side with an existing form screen (e.g., Clinic Settings'
Profile section or the Change Password screen) and confirm consistent card layout, field styling,
spacing, and typography — no one-off look.

## Scenario 6: The contract's extensibility shape is real, not just documentation

1. Using the browser's network tab (or a REST client against `rest-api.http`'s new
   `GET /me/profile` entry), inspect the response for a Doctor session.
2. **Expected**: a `doctorDetails: { specialty: "..." }` object is present; `patientDetails` is
   `null`.
3. Inspect the response for a Patient session.
4. **Expected**: a `patientDetails: { insuranceName, groupId, memberId }` object is present (fields
   individually `null` if never saved); `doctorDetails` is `null`.
5. Inspect the response for a System Admin/Clinic Admin session.
6. **Expected**: both `doctorDetails` and `patientDetails` are `null`.

## Scenario 7: The specialty migration didn't break anything already shipped

1. Before applying this feature's migrations, note an existing Doctor's specialty as shown on the
   Doctors list screen (Clinic Admin view) and in the Schedule Appointment screen's doctor dropdown
   (`"First Last - Specialty"`).
2. Apply this feature's migrations (V6 backfill, V7 drop, V8 create) and deploy this feature.
3. **Expected**: both screens still show that Doctor's specialty exactly as before — nothing
   regresses, confirming the zero-ripple design (research.md #3) actually holds end-to-end, not just
   in unit tests.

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

**Expected outcome**: `ProfileControllerIT` passes on the backend, alongside every **existing**
backend test that touches `specialty`/`DoctorService`/`UserResponse`/`DoctorSummaryResponse` — those
must pass completely unmodified, which is the concrete proof that moving `specialty` into
`doctor_details` was truly transparent to already-shipped features (research.md #3). On the
frontend, `profile.service.spec.ts`, `edit-profile.component.spec.ts`, and any updated
`app-shell.component.spec.ts` pass, and the full existing suite continues to pass unchanged.
Stylelint reports no hardcoded-color violations in any new styling.

**Expected outcome**: `ProfileControllerIT` passes on the backend; `profile.service.spec.ts`,
`edit-profile.component.spec.ts`, and any updated `app-shell.component.spec.ts` pass on the
frontend; the full existing suite on both sides continues to pass unchanged; Stylelint reports no
hardcoded-color violations in any new styling.
