# Feature Specification: Clinic Hours, Doctor Availability & Appointment Scheduling

**Feature Branch**: `007-appointment-scheduling`

**Created**: 2026-08-20

**Status**: Draft

**Input**: User description: "Feature -07: Clinic configuration & Doctor availability & Appointments. This is the main feature of the application. Clinic admin: The clinic admin will get another feature to modify the clinic information. Add a new link for the clinic admin. It can edit the clinic name & address, but not the registration id. There will be a table to set working hours of the clinic. Details: 7 columns & 4 rows. First row Sun to Sat. Second row: checkbox to set working day or non-working day. Third row start time. can take input like 08:00. Fourth row closing time. can take input like 17:00. By default this table will be open from Mon to Friday from 08:00 to 17:00. This database entry can be added at the time of clinic creation itself. Doctor schedule: Once a doctor logs in, the doctor is available all the hours the clinic is open. The doctor's top bar will get a new link: 'My schedule'. In this the doctor can enter a leave if needed. There will button called, add leave. This will open a popup. There will be a calendar to choose a date. Once they choose a date, there will be a checkbox below it, saying 'Full day' (checked by default). if the doctor unchecks, the doctor can choose availability with increments of 30 minutes. display a schedule selector where they can choose, if they are not available from 12:30 to 2:PM that day. On this page all future leaves of the doctor will be shown in a table below. All past leaves will be in another table below that. Patient appointment: Patient logs in, clicks on Appointment scheduler. First drop down: choose clinic (dropdown not needed, if user is part of only 1 clinic). Second drop down: choose doctor (display doctors 'name - speciality' based on clinic). Calendar: select day. Appointment duration: 30 min or 1 hr. Select time: Show time. Confirm appointment. One the homepage of the patient, show future appointment on top like cards. Show past appointment in a table below. Appointment lifecycle: Patient schedules an appointment -> SCHEDULED. Clinic admin or doctor cancel the appointment. In this case, a email will be sent to the patient that the appointment is cancelled, and it will be in CANCELLED state. One the patient arrives at the clinic and the patient is treated, the appointment will be in COMPLETED state. One doctor can accept only 1 appointment at a given time."

## Clarifications

### Session 2026-08-20

- Q: When a doctor adds a leave that overlaps one or more already-`SCHEDULED` appointments, what should happen to those appointments? → A: The system shows the doctor the details of every conflicting appointment and requires them to explicitly choose: cancel all of the conflicting appointments (triggering the normal cancellation + patient email) and then add the leave, or abandon adding the leave and leave those appointments untouched. No partial/selective cancellation — it's all conflicting appointments or none.
- Q: The description states only "Clinic admin or doctor cancel the appointment." Can a Patient also cancel their own upcoming appointment themselves? → A: No — only a Clinic Admin or a Doctor can cancel an appointment. A Patient's appointment cards/history are view-only with respect to cancellation.
- Q: Who marks an appointment `COMPLETED` once the patient has been treated, and from where? → A: Either the Doctor or the Clinic Admin can mark it `COMPLETED`, each from their own appointments view — this is also where both of them cancel appointments (FR-023). These views are the existing "Appointments" title-bar link already reserved (but shown as "not yet available") for the Clinic Admin and Doctor roles in Feature 003; this feature builds out that placeholder into the real screen for both roles, scoped to each viewer's own clinic. The Doctor's leave management stays on the separate "My schedule" link exactly as described — appointments and leave are kept on two distinct pages for that role.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Clinic Admin configures the clinic's profile and working hours (Priority: P1)

As a Clinic Admin, I can edit my clinic's name and address (but never its Registered ID), and set
which days of the week my clinic is open and its opening/closing time each of those days, so the
rest of the system (doctor availability, patient booking) always reflects when my clinic is
actually open.

**Why this priority**: Every other capability in this feature — a doctor's available hours, and
the time slots a patient can book — is derived from the clinic's working hours. Nothing else in
this feature can be meaningfully tested without it, and every clinic already has a sensible default
(Mon–Fri, 08:00–17:00) seeded at clinic creation, so this story also has value on its own the
moment a Clinic Admin wants to deviate from that default.

**Independent Test**: Log in as a Clinic Admin, open the new clinic-settings screen, confirm the
default Mon–Fri 08:00–17:00 hours are already showing, change the hours for a day (or mark a day
non-working), edit the clinic's name/address, save, reload the page, and confirm every change
persisted and the Registered ID field cannot be edited.

**Acceptance Scenarios**:

1. **Given** a Clinic Admin is logged in, **When** they open the clinic-settings screen (reached via
   a new link only they can see), **Then** they see the clinic's current name and address as
   editable fields, the Registered ID displayed but not editable, and a 7-column (Sunday–Saturday)
   working-hours table already populated with the clinic's current hours.
2. **Given** a brand-new clinic that a System Admin just onboarded, **When** its Clinic Admin opens
   the working-hours table for the first time, **Then** Monday through Friday show as working days
   with start time 08:00 and end time 17:00, and Saturday/Sunday show as non-working — matching the
   default seeded at clinic creation (FR-002).
3. **Given** the Clinic Admin is on the clinic-settings screen, **When** they uncheck a day's
   working-day checkbox, **Then** that day's start/end time inputs become inactive and that day is
   no longer treated as open.
4. **Given** the Clinic Admin is on the clinic-settings screen, **When** they enter a start time and
   an end time for a working day and save, **Then** the clinic's hours for that day update to
   exactly those times, applied every week on that day.
5. **Given** the Clinic Admin enters a closing time that is not later than the start time for the
   same working day, **When** they try to save, **Then** the system rejects the change and
   identifies the invalid day.
6. **Given** the Clinic Admin edits the clinic's name and/or address, **When** they save, **Then**
   the change is reflected immediately everywhere the clinic's name/address is shown (e.g., the
   Clinic Admin's own title bar, the System Admin's Registered Clinics table).
7. **Given** the Clinic Admin is on the clinic-settings screen, **When** they look for the
   Registered ID field, **Then** it is shown as read-only, with no control that lets them change it.

---

### User Story 2 - Patient books an appointment with a doctor (Priority: P1) 🎯 MVP

As a Patient, I can pick a clinic (skipped if I only belong to one), pick a doctor at that clinic,
pick a day, pick a duration (30 minutes or 1 hour), and pick from the times actually available for
that doctor that day, then confirm — so I have a scheduled appointment without needing to call the
clinic.

**Why this priority**: This is the outcome the requester explicitly called "the main feature of the
application" — everything else in this spec exists to make this booking flow correct (working
hours define the boundaries, doctor leave narrows them, the one-appointment-per-doctor-per-time
rule keeps bookings from colliding).

**Independent Test**: Log in as a Patient associated with a clinic that has at least one Doctor, go
through the booking flow end to end, confirm the appointment, and verify it now appears as a
`SCHEDULED` appointment card on the Patient's home page.

**Acceptance Scenarios**:

1. **Given** a Patient is associated with more than one clinic, **When** they click "Appointment
   scheduler," **Then** they must first choose a clinic from a dropdown before choosing a doctor;
   **Given** a Patient is associated with exactly one clinic, **When** they click "Appointment
   scheduler," **Then** that clinic is used automatically and no clinic dropdown is shown.
2. **Given** a clinic is selected (automatically or manually), **When** the Patient opens the doctor
   dropdown, **Then** it lists every Doctor at that clinic as "First Last - Specialty."
3. **Given** a Doctor is selected, **When** the Patient opens the calendar, **Then** they can select
   any day; days the clinic is closed, or on which the doctor has a full-day leave, or that have
   already passed, are not selectable.
4. **Given** a day is selected, **When** the Patient chooses a duration (30 minutes or 1 hour),
   **Then** the system shows only start times for which that full duration fits within the clinic's
   open hours for that day, the doctor's availability that day (i.e., not inside any leave window),
   and without overlapping any of that doctor's other `SCHEDULED` appointments that day.
5. **Given** available times are shown and the Patient selects one, **When** they confirm the
   appointment, **Then** a new appointment is created in `SCHEDULED` state for that Patient, Doctor,
   clinic, date, start time, and duration, and it appears on the Patient's home page.
6. **Given** two Patients are both trying to book the same doctor for an overlapping time, **When**
   the second Patient confirms after the first has already been confirmed, **Then** the second
   booking is rejected with a clear explanation that the time is no longer available (a doctor can
   only have one appointment at a time — FR-020).
7. **Given** a Patient is on their home page, **When** the page loads, **Then** their upcoming
   (`SCHEDULED`) appointments are shown as cards near the top, and their past (`COMPLETED` or
   `CANCELLED`) appointments are listed in a table below the cards.

---

### User Story 3 - Doctor manages their own availability via leave (Priority: P2)

As a Doctor, I can see a new "My schedule" link, and from there add a leave for a specific date —
either the whole day, or, by unchecking "Full day," a specific time window within that day (in
30-minute increments) — so patients can't book me for time I'm not actually available, without a
Clinic Admin needing to do anything on my behalf.

**Why this priority**: A Doctor is available for the clinic's entire working hours by default with
no configuration needed (per the requester's own description), so this story only adds value once
a Doctor needs to deviate from that default — a real but secondary need compared to the clinic
having hours at all (User Story 1) and a Patient being able to book (User Story 2).

**Independent Test**: Log in as a Doctor, open "My schedule," add a full-day leave for a future
date and a partial-day leave for another future date, confirm both appear in the "future leaves"
table, and confirm a Patient booking that Doctor no longer sees times inside either leave window.

**Acceptance Scenarios**:

1. **Given** a Doctor is logged in, **When** they look at the title bar, **Then** they see a "My
   schedule" link that takes them to their schedule page.
2. **Given** the Doctor is on their schedule page, **When** they click "Add leave," **Then** a
   pop-up opens with a calendar to pick a date and a "Full day" checkbox that is checked by default.
3. **Given** the pop-up is open with a date chosen and "Full day" still checked, **When** the Doctor
   confirms, **Then** a leave covering that entire date is added, and the Doctor is unavailable for
   booking for the whole clinic-open portion of that day.
4. **Given** the pop-up is open with a date chosen, **When** the Doctor unchecks "Full day," **Then**
   a time-range selector appears in 30-minute increments, letting them mark a specific window (e.g.,
   12:30–14:00) as unavailable that day, while the rest of that day's clinic-open hours remain
   available.
5. **Given** the Doctor confirms a leave (full-day or partial-day) that overlaps one or more
   already-`SCHEDULED` appointments, **When** the overlap is detected, **Then** the leave is not
   saved immediately — the system shows the Doctor the details of every conflicting appointment
   (patient, date, time) and presents two explicit choices: cancel all of the conflicting
   appointments and add the leave, or abandon adding the leave and leave those appointments
   untouched.
6. **Given** the Doctor is shown conflicting appointments per Scenario 5 and chooses "cancel all
   conflicting appointments and add the leave," **When** they confirm that choice, **Then** every
   conflicting appointment moves to `CANCELLED` (each affected Patient receives the same
   cancellation email as any other cancellation, FR-024) and the leave is created.
7. **Given** the Doctor confirms a leave with no conflicting appointments (the common case), **When**
   they confirm, **Then** the leave is created immediately with no extra confirmation step.
8. **Given** the Doctor is on their schedule page, **When** the page loads, **Then** all of their
   future leaves (today or later) are listed in one table, and all of their past leaves are listed
   in a separate table below it.
9. **Given** the Doctor tries to pick a time window for a partial-day leave that starts after it
   ends, or a leave date in the past, **When** they confirm, **Then** the system rejects it and
   explains why.

---

### User Story 4 - Clinic Admin and Doctor manage appointments: cancellation and completion (Priority: P2)

As a Clinic Admin or a Doctor, I can see the appointments at my clinic (or, for a Doctor, my own
appointments) in one place, cancel a `SCHEDULED` one that can no longer happen as booked — which
notifies the Patient by email and moves it to `CANCELLED` — and mark one `COMPLETED` once the
Patient has actually been seen, so the clinic's records and the Patient's appointment history stay
accurate. This builds out the "Appointments" title-bar link both roles already have today (shown as
"not yet available" since Feature 003) into the real screen.

**Why this priority**: Booking (User Story 2) is the core value; this story covers how a booked
appointment's story ends and how staff keep records accurate, which matters but isn't needed to
prove booking itself works, so it follows behind the P1 stories.

**Independent Test**: As a Clinic Admin, open "Appointments" and cancel a Patient's `SCHEDULED`
appointment; confirm the Patient receives a cancellation email and the appointment shows as
`CANCELLED` in the Patient's past-appointments table. Separately, as either a Clinic Admin or a
Doctor, mark a different `SCHEDULED` appointment `COMPLETED` from their respective "Appointments"
view and confirm it shows as `COMPLETED` in that same table.

**Acceptance Scenarios**:

1. **Given** a Clinic Admin opens "Appointments," **When** the page loads, **Then** they see every
   appointment (any state) belonging to their own clinic; **Given** a Doctor opens "Appointments,"
   **When** the page loads, **Then** they see only their own appointments.
2. **Given** a Clinic Admin or a Doctor is viewing a `SCHEDULED` appointment belonging to their own
   clinic (or, for a Doctor, their own appointment) on this screen, **When** they cancel it, **Then**
   its state becomes `CANCELLED`, an email is sent to the Patient stating the appointment was
   cancelled, and the freed time becomes bookable again for that doctor.
3. **Given** a Patient is viewing their own `SCHEDULED` appointment (e.g., on their home page card),
   **When** they look for a way to cancel it themselves, **Then** no such control is available —
   only a Clinic Admin or a Doctor can cancel an appointment (FR-025).
4. **Given** a `SCHEDULED` appointment's date/time has arrived and the Patient has been treated,
   **When** either a Clinic Admin or a Doctor (whichever belongs to that appointment's clinic) marks
   it as completed from their "Appointments" view, **Then** the appointment's state becomes
   `COMPLETED` and it moves out of the Patient's upcoming cards into their past-appointments table.
5. **Given** an appointment is already `CANCELLED` or `COMPLETED`, **When** anyone attempts to
   cancel it again or otherwise change its state, **Then** the system rejects the action — an
   appointment's lifecycle only ever moves forward (`SCHEDULED` → `CANCELLED` or `SCHEDULED` →
   `COMPLETED`), never backward or sideways.

---

### Edge Cases

- What happens when a Clinic Admin marks every day of the week as non-working? No time slots exist
  for any doctor at that clinic to be booked; the Patient booking flow shows a clear "no available
  times" message rather than an error, for every day.
- What happens when a Clinic Admin changes the working hours for a day that already has confirmed
  future appointments outside the new hours (e.g., shortens closing time from 17:00 to 15:00 with a
  16:00 appointment already booked)? The existing appointment is not automatically changed or
  cancelled by this action; it remains `SCHEDULED` at its originally booked time. (Only leave,
  handled in User Story 3's conflict-resolution flow, has a defined conflict-handling rule in this
  feature.)
- What happens if a Doctor tries to add two overlapping leave entries for the same date? The second
  one is rejected as overlapping the first, the same way overlapping appointments are rejected.
- What happens when a Patient's chosen clinic has zero doctors, or a chosen doctor has zero
  available time on the chosen day? The doctor dropdown (or, respectively, the time-selection step)
  shows a clear empty state rather than an error or a blank control.
- What happens if a Patient starts the booking flow, picks a time, but someone else's action (a new
  leave, or another Patient's confirmed booking) makes that time unavailable before they confirm?
  The confirmation is rejected with a clear message, consistent with Acceptance Scenario 6 of User
  Story 2, and the Patient can pick a different time.
- What happens to a Doctor's future leave entries if that Doctor is later removed from the system?
  Doctor removal is out of scope for this feature (and for the application overall — Feature 001
  explicitly scoped account removal/deactivation out) so this cannot occur.

## Requirements *(mandatory)*

### Functional Requirements

**Clinic profile & working hours (User Story 1)**

- **FR-001**: The system MUST let a Clinic Admin reach a clinic-settings screen via a link visible
  only to Clinic Admins, separate from the existing Doctors/Patients/Appointments links.
- **FR-002**: The system MUST seed every newly onboarded clinic with default working hours of
  Monday through Friday, 08:00 to 17:00, with Saturday and Sunday non-working, at the moment the
  clinic is created (Feature 001's clinic onboarding), with no additional action required.
- **FR-003**: The clinic-settings screen MUST let a Clinic Admin edit their clinic's Name and
  Address (address line 1, address line 2, city, state, zip, country); the Clinic's Registered ID
  MUST be displayed but MUST NOT be editable through this or any screen (consistent with Feature
  001's existing immutability rule for it).
- **FR-004**: The clinic-settings screen MUST show a working-hours table with one column per day of
  the week (Sunday through Saturday) and, per day: a checkbox for whether the clinic is open that
  day, a start time, and an end time.
- **FR-005**: For each day marked as a working day, the system MUST require a start time strictly
  earlier than the end time, and MUST reject a save attempt that violates this, identifying the
  invalid day(s).
- **FR-006**: For each day marked as non-working, the system MUST NOT require or use a start/end
  time for that day.
- **FR-007**: Saving the working-hours table MUST apply the new hours to every future date on the
  corresponding day of the week (a recurring weekly schedule), not to any specific already-booked
  date.
- **FR-008**: A Clinic Admin MUST only be able to view/edit their own clinic's profile and working
  hours, never another clinic's (consistent with Feature 001's clinic-scoping rule).

**Doctor availability & leave (User Story 3)**

- **FR-009**: By default, and without any Doctor action, a Doctor MUST be considered available for
  booking during every hour their clinic is open, per that clinic's working-hours configuration.
- **FR-010**: The system MUST show a "My schedule" link in the title bar for every logged-in Doctor,
  leading to a schedule page.
- **FR-011**: The Doctor's schedule page MUST show an "Add leave" control that opens a pop-up
  containing a calendar for choosing a single date and a "Full day" checkbox that is checked by
  default.
- **FR-012**: If "Full day" is checked when the Doctor confirms, the system MUST record a leave that
  makes that Doctor unavailable for the entirety of that date's clinic-open hours.
- **FR-013**: If the Doctor unchecks "Full day," the pop-up MUST let them choose a specific
  unavailable time window on that date, selectable in 30-minute increments, and the system MUST
  record a leave scoped to only that window (the rest of that date's clinic-open hours remains
  available).
- **FR-014**: The system MUST reject a leave whose end time is not after its start time, or whose
  date is in the past, or that overlaps another leave already recorded for that Doctor on that
  date, identifying the problem.
- **FR-015**: The Doctor's schedule page MUST show two separate tables: one listing all of that
  Doctor's leaves dated today or later ("future"), and one listing all of that Doctor's leaves dated
  before today ("past").
- **FR-016**: A Doctor MUST only be able to view/manage their own leave entries, never another
  doctor's.

**Patient booking (User Story 2)**

- **FR-017**: The system MUST let a Patient reach an appointment-booking flow from their home page
  ("Appointment scheduler"). If the Patient is associated with more than one clinic, they MUST
  first choose which clinic; if associated with exactly one, that clinic MUST be used automatically
  with no dropdown shown.
- **FR-018**: Once a clinic is determined, the system MUST let the Patient choose a Doctor from a
  list scoped to that clinic, each shown as "First Last - Specialty."
- **FR-019**: Once a Doctor is chosen, the system MUST let the Patient choose a date, then a
  duration (30 minutes or 1 hour), then a specific start time; the offered start times MUST be
  limited to those where the chosen duration fits entirely within the clinic's open hours for that
  date, does not fall inside any of that Doctor's leave for that date, and does not overlap any of
  that Doctor's other `SCHEDULED` appointments that date.
- **FR-020**: The system MUST prevent a Doctor from having two `SCHEDULED` appointments whose time
  ranges overlap, on the same date, regardless of which Patient or how the overlap was attempted.
- **FR-021**: Confirming a booking MUST create a new appointment in `SCHEDULED` state, associated
  with the chosen Patient, Doctor, clinic, date, start time, and duration.
- **FR-022**: The Patient's home page MUST show their `SCHEDULED` appointments as cards positioned
  above a table listing their `CANCELLED` and `COMPLETED` (i.e., no longer upcoming) appointments.

**Appointment lifecycle (User Story 4)**

- **FR-023**: The system MUST let a Clinic Admin or a Doctor cancel a `SCHEDULED` appointment
  belonging to their own clinic (or, for a Doctor, their own appointment), moving it to `CANCELLED`
  state, from a Clinic-Admin-wide or Doctor-own "Appointments" view respectively.
- **FR-024**: Cancelling an appointment MUST send the Patient an email stating that the appointment
  was cancelled.
- **FR-025**: A Patient MUST NOT be able to cancel their own `SCHEDULED` appointment through this
  feature; only a Clinic Admin or a Doctor (FR-023) can cancel it.
- **FR-026**: The system MUST let either a Doctor or a Clinic Admin mark a `SCHEDULED` appointment
  belonging to their own clinic (or, for a Doctor, their own appointment) as `COMPLETED`, from that
  same "Appointments" view.
- **FR-027**: An appointment's state MUST only move forward — `SCHEDULED` to either `CANCELLED` or
  `COMPLETED` — and once in `CANCELLED` or `COMPLETED`, it MUST NOT be changed to any other state.
- **FR-028**: When a Doctor's newly confirmed leave (full-day or partial-day) overlaps one or more
  `SCHEDULED` appointments, the system MUST NOT save the leave immediately. It MUST instead show the
  Doctor the details of every conflicting appointment and require them to explicitly choose one of:
  (a) cancel all of the conflicting appointments (per FR-023/FR-024) and then create the leave, or
  (b) abandon adding the leave, leaving every conflicting appointment `SCHEDULED` and untouched.
  There is no partial/selective option — it is all conflicting appointments or none.
- **FR-029**: A Clinic Admin's "Appointments" view MUST show every appointment (in any state)
  belonging to their own clinic; a Doctor's "Appointments" view MUST show only that Doctor's own
  appointments (in any state).

### Key Entities

- **Clinic Working Hours** (extends the existing Clinic entity, Feature 001): for each day of the
  week, whether the clinic is open that day, and if so, its start and end time. One set per Clinic,
  seeded with a default (Mon–Fri 08:00–17:00) at clinic creation, editable only by that clinic's
  Clinic Admin.
- **Doctor Leave**: a date, and either a full-day flag or a specific start/end time window on that
  date, belonging to exactly one Doctor, marking them unavailable for booking during that window.
- **Appointment**: a Patient, a Doctor, the Doctor's Clinic, a date, a start time, a duration (30 or
  60 minutes), and a state (`SCHEDULED`, `CANCELLED`, or `COMPLETED`). Created by a Patient booking
  action; transitions to `CANCELLED` (with a Patient-facing cancellation email) or `COMPLETED` per
  Requirements above.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: A Clinic Admin can update their clinic's working hours and see those hours reflected
  in what a Patient is offered to book within the same day, with no support intervention needed.
- **SC-002**: A Patient can go from clicking "Appointment scheduler" to a confirmed appointment in
  under 2 minutes for a clinic they already belong to.
- **SC-003**: 100% of attempts to double-book a doctor for an overlapping time are rejected with a
  clear explanation, verified across concurrent booking attempts.
- **SC-004**: 100% of appointment cancellations result in the affected Patient receiving a
  cancellation email and seeing the correct `CANCELLED` state on their own appointment history.
- **SC-005**: A Doctor can add a leave (full-day or partial-day) in under 1 minute, and that leave
  is reflected in what Patients are offered to book within the same interaction (no delay).
- **SC-006**: 0% of appointments ever exist in an invalid state transition (e.g., `CANCELLED` back
  to `SCHEDULED`), verified across all state-changing actions in this feature.

## Assumptions

- "Clinic" in the requester's description of the Clinic Admin's and Doctor's actions refers to the
  existing Clinic Admin and Doctor roles from Feature 001; no new roles are introduced.
- The working-hours table's "7 columns & 4 rows" describes the table's visual layout (a day-name
  header row, a working/non-working row, a start-time row, and an end-time row, one column per day)
  rather than a literal data-storage shape; the underlying data is one working-day flag plus
  optional start/end time per day of the week, per clinic.
- A leave entry covers exactly one calendar date (full day or a single time window within it); a
  multi-day leave is represented as multiple single-date leave entries, since the requester's
  description ("choose a date," singular) does not describe a date-range picker. Editing or
  deleting an already-added leave entry is out of scope for this feature — only adding one was
  requested; a Doctor who needs to change a leave can be revisited in a future feature.
- Available appointment start times are offered in the same 30-minute increments used for leave
  time windows, for consistency, rather than a separate/finer granularity not mentioned by the
  requester.
- A Patient cannot select a date or time that has already passed, and cannot book more than one
  appointment with the same doctor at overlapping times (the doctor-side one-at-a-time rule, FR-020,
  inherently prevents this regardless of which Patient is booking).
- This feature does not add any restriction on a single Patient holding multiple appointments with
  different doctors (or the same doctor at non-overlapping times) — no such restriction was
  requested.
- Appointment and leave times are treated as plain local values (no multi-timezone handling),
  consistent with how dates/times are already handled elsewhere in the application (e.g., Date of
  Birth).
- The cancellation email's content/format follows the same plain, best-effort pattern already
  established for the onboarding welcome email (Feature 001 FR-020/FR-020a) — delivery failure does
  not block the cancellation itself from taking effect.
- Doctor removal/deactivation remains out of scope for the application (per Feature 001's existing
  Assumptions), so no requirement here addresses what happens to leave or appointments if a doctor
  account is ever removed.
- This feature reuses, rather than duplicates, the title-bar links Feature 003 already reserved but
  left as "not yet available" placeholders: the Clinic Admin's and Doctor's existing "Appointments"
  link becomes the real cancel/complete screen in User Story 4 (scoped to that viewer's own clinic
  or own appointments, per FR-029), and the Patient's existing "Schedule appointment" link becomes
  the booking flow in User Story 2. The Doctor's new "My schedule" link (User Story 3) is additional
  and stays scoped to leave management only, kept separate from the Doctor's "Appointments" link, so
  leave and appointments remain two distinct pages for that role as the requester described. The
  Patient's own separate "Appointments" placeholder link is not touched by this feature — the
  requester's description places a Patient's appointments on their home page (User Story 2,
  Acceptance Scenario 7) instead, so that placeholder link remains unbuilt and can be revisited
  later (e.g., retired in favor of the home page, or built out as an alternate view).
