# Quickstart: Clinic Hours, Doctor Availability & Appointment Scheduling

Validates this feature end-to-end against the acceptance scenarios in `spec.md`, using the new
endpoints in `contracts/appointment-scheduling-api.yaml` plus the existing Feature 001 onboarding
endpoints. See `data-model.md` for the new tables and `research.md` for the slot-computation and
double-booking-prevention design this quickstart exercises.

## Prerequisites (local dev/test)

- Local PostgreSQL running, backend and frontend installed, per Feature 001's quickstart (this
  feature's migration, `V3__add_appointment_scheduling.sql`, applies automatically via Flyway on
  backend startup).
- A System Admin session (seeded credentials, Feature 001's quickstart), used to onboard a fresh
  Clinic (creating its Clinic Admin) for these scenarios, so its working hours start at the FR-002
  default with no prior data to interfere with slot computation.
- At least one Doctor and one Patient onboarded into that clinic (Features 005/006's flows).

## Setup

1. From `modules/appointment-scheduler-backend`, run `./gradlew bootRun`.
2. From `modules/appointment-scheduler-web-ui`, run `ng serve`.
3. Log in as the System Admin, onboard a fresh Clinic, then log in as its Clinic Admin and onboard
   one Doctor and one Patient (per Features 005/006's quickstarts).

## Scenario 1 — Clinic Admin edits profile & working hours (User Story 1)

1. As the Clinic Admin, click "Clinic settings" — **expect** the clinic's current name/address as
   editable fields, the Registered ID shown but not editable, and a 7-column working-hours table
   already showing Monday–Friday open 08:00–17:00 and Saturday/Sunday non-working (the FR-002
   default, seeded at clinic creation).
2. Uncheck Wednesday's working-day checkbox — **expect** its start/end time inputs to become
   inactive.
3. Change Tuesday's hours to 09:00–18:00 and save — **expect** the save to succeed and, on reload,
   the new hours (and Wednesday's non-working state) to still be showing.
4. Try setting a working day's end time earlier than its start time and save — **expect** rejection
   identifying that day.
5. Edit the clinic's name and save — **expect** the change reflected in the Clinic Admin's own title
   bar and (as the System Admin) in the Registered Clinics table.

## Scenario 2 — Patient books an appointment (User Story 2)

1. As the Patient (associated with only this one clinic), click "Schedule appointment" — **expect**
   no clinic dropdown (only one clinic), and a doctor dropdown listing the onboarded Doctor as
   "First Last - Specialty."
2. Pick that Doctor, then a day within the clinic's working hours (per Scenario 1's Tuesday change,
   pick a Tuesday) — **expect** the calendar to only allow selectable open days.
3. Pick a 30-minute duration — **expect** a list of start times, each fitting fully within 09:00–18:00.
4. Pick a start time and confirm — **expect** a new `SCHEDULED` appointment, and the Patient's home
   page now shows it as a card near the top.
5. Repeat the booking flow for the exact same Doctor/day/start time as step 4 — **expect** that time
   no longer offered among the available start times (it's now occupied).

## Scenario 3 — Doctor adds leave with no conflicts (User Story 3)

1. As the Doctor, click "My schedule" — **expect** an "Add leave" button and two tables (future and
   past leaves, both empty initially).
2. Click "Add leave," pick a future date with no existing appointment, leave "Full day" checked, and
   confirm — **expect** it saved immediately (no conflict step) and now showing in the future-leaves
   table.
3. Click "Add leave" again, pick a different future date, uncheck "Full day," and mark 12:30–14:00
   unavailable — **expect** it saved, and (as the Patient) that specific window no longer offered
   when booking that Doctor that date, while times outside it remain available.

## Scenario 4 — Doctor adds leave that conflicts with a SCHEDULED appointment (User Story 3, Question 1)

1. As the Patient, book a new appointment with the Doctor on a specific future date/time (per
   Scenario 2).
2. As the Doctor, add a full-day leave for that same date and confirm — **expect** the leave is
   *not* saved yet; instead, the pop-up shows the conflicting appointment's details (patient, date,
   time) and offers two explicit choices: cancel all conflicting appointments and add the leave, or
   abandon the leave.
3. Choose "abandon the leave" — **expect** the pop-up closes, no leave was created, and the
   appointment is still `SCHEDULED`.
4. Repeat steps 1–2, this time choosing "cancel all conflicting appointments and add the leave" —
   **expect** the leave is created, the appointment moves to `CANCELLED`, and (checking the mail
   catcher, or the backend log if none is running) a cancellation email was attempted for the
   Patient.

## Scenario 5 — Clinic Admin and Doctor manage appointments: cancel & complete (User Story 4)

1. As the Patient, book a fresh appointment (Scenario 2).
2. As the Clinic Admin, open "Appointments" — **expect** every appointment belonging to the clinic,
   including this one, in any state.
3. Cancel that appointment — **expect** it becomes `CANCELLED`, the Patient receives a cancellation
   email, and it now appears in the Patient's past-appointments table (not the upcoming cards).
4. As the Patient, book another fresh appointment. As the Doctor, open "Appointments" — **expect**
   only their own appointments (not other doctors', if any exist).
5. Mark that appointment `COMPLETED` from the Doctor's "Appointments" view — **expect** it moves to
   `COMPLETED` and appears in the Patient's past-appointments table.
6. Attempt to cancel the now-`COMPLETED` appointment again — **expect** rejection (FR-027 — no
   transition out of a terminal state).
7. As the Patient, view that same appointment on the home page — **expect** no cancel control is
   available anywhere for it (FR-025).

## Scenario 6 — Double-booking is rejected under concurrency (SC-003)

1. As the Patient, start the booking flow for the Doctor and pick a specific available start time,
   but do not yet confirm.
2. In a second session (or as a script issuing the same `POST /appointments` request directly),
   book that exact same Doctor/date/start time and confirm it succeeds (`201`).
3. Now confirm the first (still-pending) booking attempt from step 1 — **expect** it to fail with a
   clear "no longer available" message (`409`), not a second appointment silently created —
   demonstrating that the `appointment_slots` unique constraint (research.md #3), not just the
   upfront availability check, is what actually prevents the double-booking.

## Cross-cutting checks

- **Nav reuse (research.md #5)**: confirm the Clinic Admin's and Doctor's "Appointments" link and
  the Patient's "Schedule appointment" link — present since Feature 003 as "not yet available" —
  now lead to the real screens built in this feature, with no new/duplicate nav links added beyond
  "Clinic settings" (Clinic Admin) and "My schedule" (Doctor).
- **Empty states**: a Doctor with zero leave entries sees a clear empty state in both tables; a
  Clinic Admin/Doctor with zero appointments sees a clear empty state on "Appointments"; a Patient
  booking a Doctor with a fully-booked/on-leave day sees a clear "no available times" message.
  rather than an error or blank control.
- **Theme conformance**: all new screens use the shared Material theme from Feature 002 (no
  hardcoded colors) — `npm run stylelint` in `modules/appointment-scheduler-web-ui` should still
  pass with zero violations.
- **Toast consistency**: booking confirmation, leave-added confirmation, and
  cancel/complete-action confirmations all use the existing toast mechanism (Feature 004), styled
  identically to every other success/failure toast in the app.
- **Backend tests**: run the full backend suite (`./gradlew test` in
  `modules/appointment-scheduler-backend`) and confirm the new `*ControllerIT` tests — including
  the concurrent-double-booking test from Scenario 6 — pass alongside every existing test.
