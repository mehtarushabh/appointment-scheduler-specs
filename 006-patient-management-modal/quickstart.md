# Quickstart: Patient Management (List, Detail, and Modal Add)

Validates this feature end-to-end against the acceptance scenarios in `spec.md`, using the existing
`GET/POST /clinics/{clinicId}/patients` endpoints from
`appointment-scheduler-specs/001-foundation-user-onboarding/contracts/onboarding-api.yaml`. No new
or changed endpoint, no `data-model.md`, and no `contracts/` exist for this feature — see `plan.md`
for why (frontend-only change, no new persisted data).

## Prerequisites (local dev/test)

- Local PostgreSQL running, backend and frontend installed, per Feature 001's quickstart.
- A Clinic Admin account, reached the same way Feature 005's quickstart reaches one: log in as the
  seeded System Admin, onboard a clinic (creating its first Clinic Admin), then log in as that
  Clinic Admin.

## Setup

1. From `modules/appointment-scheduler-backend`, run `./gradlew bootRun`.
2. From `modules/appointment-scheduler-web-ui`, run `ng serve`.
3. Log in as a Clinic Admin (see Prerequisites), then click "Patients" in the title bar to reach the
   Patients page.

## Scenario 1 — Patients page baseline (User Story 3)

1. With zero patients registered yet for this clinic, **expect** the Patients page to show a clear
   empty-state message rather than an empty or missing table.
2. **Expect** an "Add a new patient" button/control positioned at the top right of the page.

## Scenario 2 — Adding a new patient via the pop-up (User Story 2)

1. Click "Add a new patient" — **expect** a pop-up to open over the Patients page (the page
   underneath does not navigate away) with fields for first name, last name, email, date of birth,
   and address.
2. Click submit with a field left blank — **expect** the pop-up to stay on the fields step and
   identify the specific missing/invalid field(s).
3. Fill every field with valid data using an email that does not yet exist anywhere in the system,
   and submit — **expect** the pop-up to move to a confirmation step showing everything just
   entered, read-only, with no patient created yet (confirm by checking the Patients table has not
   changed).
4. Click "Back" on the confirmation step — **expect** to return to the fields step with every
   previously entered value still filled in.
5. Move forward to the confirmation step again, then click "Confirm" — **expect** the pop-up to
   close, a green success toast reading something like "Patient Jamie Rivera onboarded
   successfully," and the new patient to appear in the Patients table without a manual page
   refresh.

## Scenario 3 — Linking an existing patient from another clinic (User Story 2, create-or-link)

1. As the System Admin, onboard a second clinic with its own Clinic Admin.
2. As that second clinic's Clinic Admin, use "Add a new patient" to register a patient using the
   **same email** as the patient created in Scenario 2 (still associated with the first clinic) —
   fill the remaining fields with any valid data and confirm.
3. **Expect** the same success toast treatment as Scenario 2 (no error), and the patient to appear
   in this second clinic's Patients table too — **expect** no duplicate Patient account was created
   (per Feature 001, FR-007); the same underlying person is now linked to both clinics.

## Scenario 4 — Failure and dismissal handling (User Story 2)

1. Repeat Scenario 2 using an email that belongs to an existing **Doctor** or **Clinic Admin**
   account (a different role) — **expect** a red failure toast with the server's reason, and
   **expect** the pop-up to return to the fields step with the entered values still present so they
   can be corrected rather than re-typed from scratch.
2. Open "Add a new patient" again, fill in some fields, then dismiss the pop-up (close/cancel
   control, or click outside it) without submitting — **expect** it to close with no new patient in
   the table.

## Scenario 5 — Viewing a patient's full details (User Story 1)

1. On the Patients table (with at least the patient created in Scenario 2 present), click that
   patient's row — **expect** it to expand in place, showing the patient's full details: first
   name, last name, email, date of birth, and full address — without navigating away from the
   Patients page.
2. Click the same row again — **expect** the detail view to collapse.
3. Expand two different patients' rows at once — **expect** both to stay expanded independently,
   the same way the Doctors table (Feature 005) and the System Admin's Registered Clinics table
   (Feature 003) already behave.

## Cross-cutting checks

- **No dead route**: navigating directly to `/patients/new` should no longer resolve to the old
  full-page form (it is removed per `research.md`) — confirm the route table (`app.routes.ts`) no
  longer contains it.
- **Theme conformance**: the pop-up and expanded row detail use the shared Material theme from
  Feature 002 (no hardcoded colors) — `npm run stylelint` in `modules/appointment-scheduler-web-ui`
  should still pass with zero violations after this feature's changes.
- **Toast consistency**: the success/failure toasts shown by the pop-up look identical in styling
  to the toasts already shown by the Doctors pop-up (Feature 005) and the other onboarding forms
  (Feature 004), differing only in message text.
- **Date picker**: opening the date-of-birth picker inside the pop-up must not throw an `NG0201`
  console error (the `DateAdapter` issue found and fixed during Feature 005) — confirm the calendar
  opens and a date can be selected.

## Out of scope for this quickstart

Any equivalent modal/confirm/row-expansion treatment for the Clinic Admins screen (onboarding
another Clinic Admin) is a separate, not-yet-specified feature and is not exercised here (per
`spec.md` Assumptions, this feature covers Patients only).
