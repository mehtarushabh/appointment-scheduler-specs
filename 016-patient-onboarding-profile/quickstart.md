# Quickstart: Validating Patient Onboarding & Profile Completion

A repeatable, manual validation checklist for this feature end-to-end. It does not duplicate the
design decisions in `research.md`/`data-model.md` or the contract in
`contracts/patient-profile-api.yaml` — it only documents how to run and check the result.

## Prerequisites

- Java 25 + Gradle wrapper (`./gradlew.bat`), matching `modules/appointment-scheduler-backend`
- Node.js + npm, matching `modules/appointment-scheduler-web-ui/package.json`
- PostgreSQL running locally with all migrations applied (through `V13`)
- A seeded Clinic Admin and Doctor for the same clinic; at least one existing Patient already
  associated with a *different* clinic (to exercise the cross-clinic link path)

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

## Scenario 1: Onboarding an existing Patient by email only (User Story 1, SC-001)

1. As a Clinic Admin, open "Add a new patient" and enter the email of the Patient already
   associated with a different clinic (Prerequisites).
2. **Expected**: the patient's basic information (name, date of birth, address, and Biological
   Sex/Personal Phone if they've already supplied them) appears, with the message "This patient
   already exists in the system, click Confirm to add this patient to this clinic." No other field
   is requested.
3. Click Confirm.
4. **Expected**: the patient now appears in this clinic's Patients list; no duplicate Patient
   account was created (check via `GET /clinics/me/patients/lookup?email=` still returning the same
   `id`).

## Scenario 2: Onboarding a brand-new Patient (User Story 1, SC-002)

1. Enter an email that matches no existing account.
2. **Expected**: a form requesting First Name, Last Name, Date of Birth, and Address only —
   **no** Biological Sex or Personal Phone field appears here.
3. Submit valid values.
4. **Expected**: the Patient account is created, appears in the Patients list, and — per Scenario
   4 below — starts with an incomplete profile.

## Scenario 3: Email belongs to a non-Patient account (FR-006)

1. Enter the email of an existing Doctor or Clinic Admin.
2. **Expected**: the attempt is rejected with a clear message that the email belongs to a
   different type of account — before any other field is requested.

## Scenario 4: Patient completes their profile section-by-section (User Story 2, SC-004)

1. Log in as the Patient created in Scenario 2, and open Edit Profile (account menu, top right) —
   this is the one page Sections 1-5 all live on; there is no separate "Patient Profile" page.
2. **Expected**: Section 1 shows the Clinic Admin's entered values, with Biological Sex and
   Personal Phone still blank/required; below it, Sections 2 (Emergency Contact), 3 (Insurance), and 4
   (Clinical History) are visible and available as expandable panels, in any order.
3. Fill in Biological Sex and Personal Phone; save.
4. Open Section 2, fill in only Contact Full Name and Relationship (leave Primary Phone blank), and
   attempt to save the section as complete.
5. **Expected**: Section 2 is not yet satisfied (Primary Phone is required) — the overall profile
   remains incomplete; scheduling is still blocked (Scenario 7).
6. Fill in Primary Phone and save again; log out and log back in.
7. **Expected**: every value entered so far is still present — nothing was lost across the
   incomplete save/resume cycle.

## Scenario 5: Declaring "none" for medications/allergies (FR-015)

1. As the same Patient, open Section 4 and save it with zero medications and zero allergies (using
   whatever "no current medications"/"no known allergies" affordance the UI offers), plus non-blank
   personal history, family history, and preferred pharmacy text.
2. **Expected**: the save succeeds and Section 4 counts as satisfied — an empty list is a valid,
   deliberate answer, not a block (`medicationsReviewed`/`allergiesReviewed` both become `true`).

## Scenario 6: Insurance policyholder auto-fill on "Self" (FR-014)

1. Open Section 3, fill in Insurance Payer Name and Policy/Member ID, mark "no group number", set
   Policyholder Relationship to "Self".
2. **Expected**: Policyholder Date of Birth and Policyholder Biological Sex pre-fill from the
   Patient's own Section 1 values.
3. Save. Afterward, edit the Patient's own Biological Sex in Section 1 and save again.
4. **Expected**: the already-saved policyholder value from step 2 does **not** silently change —
   confirming the pre-fill is a one-time copy, not a live link (research.md #2/data-model.md).

## Scenario 7: Scheduling is blocked until the profile is fully complete (User Story 2 scenario 5/8, FR-020, FR-025, SC-003)

1. With Sections 2-4 still incomplete (or Section 5 not yet accepted), view this Patient's home page.
2. **Expected**: a "Your profile is incomplete" banner is shown with a "Complete now" button linking
   to Edit Profile, and the "Schedule appointment" nav link is disabled (FR-025) — not just clickable-
   but-doomed-to-fail.
3. Bypass the disabled nav link by navigating to the scheduling page directly (e.g. re-entering the
   URL), and attempt to schedule an appointment as this Patient.
4. **Expected**: the attempt is blocked with a clear explanation that the profile must be complete
   first — no appointment is created (FR-020 remains the actual enforcement point, independent of
   the proactive UI in step 2).
5. Complete every remaining section and accept both Section 5 documents (Scenario 8).
6. **Expected**: scheduling now succeeds, the home page banner is gone, and the nav link is enabled
   again — without needing to log out and back in.

## Scenario 8: Legal consents — view, accept, immutable record (User Story 3, SC-005)

1. Open Section 5. **Expected**: both "Consent to Treat v1" and "Notice of Privacy Practices (NPP)
   v1" are listed, each viewable in full before acceptance.
2. Accept "Consent to Treat" by typing a full name as signature.
3. **Expected**: the document shows as accepted; inspecting `GET /me/profile`'s
   `consentStatuses` (or the equivalent UI) shows `accepted: true` with a timestamp.
4. Using a REST client against `rest-api.http`'s new `/me/profile/consents` entry, attempt to
   `POST` a request body that includes a fabricated `ipAddress`, `userAgent`, or `documentVersion`
   field.
5. **Expected**: those fields are ignored — the created record's `ipAddress`/`userAgent` match the
   actual request, and `documentVersion` matches the server's current version for that document
   type, regardless of what was sent (research.md #7, #9 — the adversarial case this design
   specifically defends against).
6. Accept the NPP document the same way.
7. **Expected**: `profileComplete` becomes `true` once this was the last outstanding requirement,
   and Scenario 7's scheduling block clears.

## Scenario 9: Clinic Admin and Doctor can view a patient's whole profile, read-only (FR-024)

1. As the Clinic Admin who onboarded this Patient, open their record from the Patients list.
2. **Expected**: the full profile — Section 1 through the Section 5 consent statuses — is visible,
   with no edit affordance anywhere on this screen.
3. Log in as a Doctor at the same clinic and open the same patient's record (via the `doctor/patients`
   screen, no longer a "coming soon" placeholder).
4. **Expected**: the same read-only full profile is visible to the Doctor.
5. Log in as a Clinic Admin or Doctor at a *different* clinic (one with no association to this
   patient) and attempt `GET /clinics/me/patients/{patientId}/profile` directly for this patient's
   id.
6. **Expected**: `403 Forbidden` — clinic-scoping is enforced, not just hidden in the UI.

## Scenario 10: A new requirement re-flags a previously-complete Patient (User Story 4, SC-006) — adversarial

1. With the Patient from Scenario 8 now fully complete, have them schedule and confirm one
   appointment.
2. Simulate a new requirement being introduced — e.g., bump `NPP`'s current version constant in code
   to `"v2"` (or add a new required document type) and redeploy/restart the backend.
3. Without the Patient changing anything, check their profile completeness again (re-login, or
   re-check `GET /me/profile`).
4. **Expected**: `profileComplete` is now `false`, and `consentStatuses` shows the NPP entry as
   `accepted: false` with `acceptedVersion: "v1"` (the old acceptance record is untouched, just no
   longer current) — this happens automatically with no explicit re-flagging step (research.md #5).
5. **Expected**: the appointment booked in step 1 is still present and unaffected — check the
   Patient's/Clinic's appointments list.
6. Attempt to schedule a *new* appointment as this Patient.
7. **Expected**: blocked, same as Scenario 7, until the new NPP version is accepted.
8. Accept the new NPP version.
9. **Expected**: `profileComplete` returns to `true`; every other section's previously-entered data
   (Emergency Contact, Insurance, Clinical History, the still-current Consent to Treat acceptance)
   is untouched — only the changed requirement needed to be redone (research.md #5, FR-022).

## Scenario 11: Concurrent onboarding of the same brand-new email — adversarial

1. Using two REST client tabs (or `rest-api.http` fired twice quickly), submit `POST
   /clinics/me/patients` with the *same* brand-new email, from two different clinics, at nearly the
   same time.
2. **Expected**: exactly one Patient account is created; the second request either links to the
   just-created account or receives a transient conflict it can safely retry — no duplicate Patient
   row and no unhandled server error, consistent with the existing email-uniqueness constraint
   (Feature 001 FR-009) and `GlobalExceptionHandler`'s `DataIntegrityViolationException` safety net.

## Scenario 12: Automated gates still pass

```bash
cd modules/appointment-scheduler-backend
./gradlew.bat test
```

```bash
cd modules/appointment-scheduler-web-ui
npm test
npm run stylelint
```

**Expected outcome**: new integration tests (`PatientLookupControllerIT`/`PatientOnboardingControllerIT`
extensions, `ProfileControllerIT` extensions, `AppointmentServiceIT`'s new incomplete-profile guard
case) pass, alongside every **existing** test unmodified — in particular, anything exercising
`patient_details`/`doctorDetails` before this feature's changes, proving Section 3's contract move
(research.md #16) was applied consistently on both sides of the stack rather than leaving a stale
frontend call site. On the frontend, the full existing suite continues to pass, plus new specs for
Sections 2-5's section sub-components and `patient-profile.service.spec.ts`, and the extended
`edit-profile.component.spec.ts`/`app-shell.component.spec.ts`/`patient-home.component.spec.ts`
covering the accordion, the disabled nav link, and the incomplete-profile banner (research.md #14's
revision, FR-025). Stylelint reports no hardcoded-color violations in any new styling.
