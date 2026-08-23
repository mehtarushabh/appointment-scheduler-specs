# Quickstart: Doctor Management (List, Detail, and Modal Add)

Validates this feature end-to-end against the acceptance scenarios in `spec.md`, using the existing
`GET/POST /clinics/{clinicId}/doctors` endpoints from
`appointment-scheduler-specs/001-foundation-user-onboarding/contracts/onboarding-api.yaml`. No new
or changed endpoint, no `data-model.md`, and no `contracts/` exist for this feature — see `plan.md`
for why (frontend-only change, no new persisted data).

## Prerequisites (local dev/test)

- Local PostgreSQL running, backend and frontend installed, per Feature 001's quickstart.
- A Clinic Admin account, reached the same way Feature 003's quickstart Scenario 2 reaches one: log
  in as the seeded System Admin, onboard a clinic (creating its first Clinic Admin), then log in as
  that Clinic Admin.

## Setup

1. From `modules/appointment-scheduler-backend`, run `./gradlew bootRun`.
2. From `modules/appointment-scheduler-web-ui`, run `ng serve`.
3. Log in as a Clinic Admin (see Prerequisites), then click "Doctors" in the title bar to reach the
   Doctors page.

## Scenario 1 — Doctors page baseline (User Story 3)

1. With zero doctors onboarded yet for this clinic, **expect** the Doctors page to show a clear
   empty-state message rather than an empty or missing table.
2. **Expect** an "Add a new doctor" button/control positioned at the top right of the page.

## Scenario 2 — Adding a doctor via the pop-up (User Story 2)

1. Click "Add a new doctor" — **expect** a pop-up to open over the Doctors page (the page underneath
   does not navigate away) with fields for first name, last name, email, date of birth, specialty,
   and address.
2. Click submit with a field left blank — **expect** the pop-up to stay on the fields step and
   identify the specific missing/invalid field(s).
3. Fill every field with valid data and submit — **expect** the pop-up to move to a confirmation
   step showing everything just entered, read-only, with no doctor created yet (confirm this by
   checking the Doctors table has not changed).
4. Click "Back" on the confirmation step — **expect** to return to the fields step with every
   previously entered value still filled in (nothing cleared).
5. Move forward to the confirmation step again, then click "Confirm" — **expect** the pop-up to
   close, a green success toast reading something like "Doctor Jordan Rivera onboarded
   successfully," and the new doctor to appear in the Doctors table without a manual page refresh.
6. Repeat steps 1–3 and 5 using the same email address as the doctor just created — **expect** a red
   failure toast with the server's reason (an email-already-in-use message), and **expect** the
   pop-up to return to the fields step with the entered values still present so they can be
   corrected rather than re-typed from scratch.
7. Open "Add a new doctor" again, fill in some fields, then dismiss the pop-up (close/cancel control,
   or click outside it) without submitting — **expect** it to close with no new doctor in the table.

## Scenario 3 — Viewing a doctor's full details (User Story 1)

1. On the Doctors table (with at least the doctor created in Scenario 2 present), click that
   doctor's row — **expect** it to expand in place, showing the doctor's full details: first name,
   last name, email, date of birth, specialty, and full address — without navigating away from the
   Doctors page.
2. Click the same row again — **expect** the detail view to collapse.
3. Expand two different doctors' rows at once — **expect** both to stay expanded independently, the
   same way the System Admin's Registered Clinics table already behaves (Feature 003).

## Cross-cutting checks

- **No dead route**: with the feature in place, navigating directly to `/doctors/new` should no
  longer resolve to the old full-page form (it is removed per `research.md` #5) — confirm the route
  table (`app.routes.ts`) no longer contains it.
- **Theme conformance**: the pop-up and expanded row detail use the shared Material theme from
  Feature 002 (no hardcoded colors) — `npm run stylelint` in `modules/appointment-scheduler-web-ui`
  should still pass with zero violations after this feature's changes.
- **Toast consistency**: the success/failure toasts shown by the pop-up look identical in styling
  (background/border colors, position, auto-dismiss timing) to the toasts already shown by the
  Patient/Clinic-Admin onboarding forms (Feature 004), differing only in message text.

## Out of scope for this quickstart

Any equivalent modal/confirm/row-expansion treatment for the Patients or Clinic Admins screens is a
separate, not-yet-specified feature and is not exercised here (per `spec.md` Assumptions, this
feature covers Doctors only).
