# Quickstart: Validating Appointment Filters

This guide is a repeatable, manual validation checklist for confirming the new Appointments-page
filters work end-to-end, for all three roles. It does not duplicate the design decisions in
`research.md`/`data-model.md` or the contract in `contracts/appointment-filters-api.yaml` — it
only documents how to run and check the result.

## Prerequisites

- Java 25 + Gradle wrapper (`./gradlew.bat`), matching `modules/appointment-scheduler-backend`
- Node.js + npm, matching `modules/appointment-scheduler-web-ui/package.json`'s `packageManager`
- PostgreSQL running locally with the existing dev database/migrations applied, ideally with the
  bulk seed data so a clinic genuinely has more than one doctor and more than one patient to
  select in the multi-select filters
- A seeded Clinic Admin login, Doctor login, and Patient login, each with a mix of Scheduled,
  Cancelled, and Completed appointments spanning more than two months of dates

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

## Scenario 1: One unified list replaces the two tables, with the right defaults (Acceptance Scenario 1, SC-005)

1. Log in as a Clinic Admin and open Appointments.
2. **Expected**: one list/table is shown — not a separate "Scheduled" table and "Past
   appointments" table. Status reads "All," From date is today, To date is today + 2 months.
3. **Expected**: the list includes appointments of every status (Scheduled, Cancelled, Completed)
   within that date range, all in one table.

## Scenario 2: Every filter updates the list immediately, with no Search button (Acceptance Scenarios 2-3, SC-001, SC-002)

1. Change Status to "Scheduled."
2. **Expected**: the list updates immediately to show only Scheduled appointments — no button
   click anywhere in this flow.
3. Change Status back to "All," then change the From date to a later date.
4. **Expected**: the list updates immediately to exclude anything before the new From date.
5. Using the browser's network tab, confirm each change above fired exactly one
   `POST .../appointments/search` request with an updated `criteria`, and confirm no request has a
   `criteria` object requesting an unfiltered, unbounded result.

## Scenario 3: Doctor/Patient filters appear only where they make sense (User Story 2, SC-003)

1. As the Clinic Admin from Scenario 1, confirm both a Doctor filter and a Patient filter are
   present.
2. Check two or more doctors in the Doctor filter.
3. **Expected**: the list immediately narrows to appointments with any of the selected doctors
   (Acceptance Scenario 4); unchecking all of them widens it back out (Acceptance Scenario 6).
4. Log out, log in as a Doctor, and open Appointments.
5. **Expected**: no Doctor filter is present; a Patient filter is present. Check two or more
   patients and confirm the same immediate-narrowing behavior (Acceptance Scenario 5).
6. Log out, log in as a Patient, and open Appointments.
7. **Expected**: no Patient filter is present. A Doctor filter is present only if this patient has
   more than one doctor to choose from; select one and confirm the list narrows accordingly.

## Scenario 4: Filters combine, not override each other (Acceptance Scenario 7)

1. As the Clinic Admin, set Status to "Scheduled," narrow the date range, and select one doctor.
2. **Expected**: the list reflects all three restrictions at once (only Scheduled, only within the
   date range, only that doctor) — not just the most recently changed filter.

## Scenario 5: Typing narrows the checkbox options, not the appointments list (Assumptions)

1. Open the Doctor (or Patient) filter's dropdown and type part of a name.
2. **Expected**: only matching names remain visible as checkbox options; the appointments list
   itself does not change until an option is actually checked.
3. Using the network tab, confirm typing alone triggers no new request — the option list was
   already fetched once when the dropdown was first used.

## Scenario 6: The date range can never become invalid (Edge Cases, FR-006)

1. Try to pick a From date after the current To date.
2. **Expected**: the date picker does not allow selecting a date past the current To date (or
   symmetrically for To before From) — there is no way to reach an invalid combination, and no
   error message is ever shown for this.

## Scenario 7: Cancel/Complete still work exactly as before, inside the unified list (Edge Cases, SC-004)

1. As the Clinic Admin or Doctor, with Status set to "All" so Scheduled and non-Scheduled rows
   both appear together, confirm Cancel/Complete buttons appear only on Scheduled rows.
2. Select Complete on a Scheduled row.
3. **Expected**: exactly as before this feature, the row's status updates and the action buttons
   disappear from that row — no manual refresh needed, no separate table for it to "move to."
4. As a Patient, confirm no Cancel/Complete controls are present on any row (unchanged from today).

## Scenario 8: Paging reflects the current filters (Acceptance Scenario 8)

1. As the Clinic Admin, with a clinic that has more than one page of matching appointments at the
   default filters, page forward once.
2. Change any filter (e.g., Status).
3. **Expected**: the list returns to the first page of the new, filtered result — not the second
   page of the old one (FR-015).

## Scenario 9: Automated gates still pass

```bash
cd modules/appointment-scheduler-backend
./gradlew.bat test
```

```bash
cd modules/appointment-scheduler-web-ui
npm test
npm run stylelint
```

**Expected outcome**: `AppointmentControllerIT`'s cases covering `doctorIds`/`patientIds`
filtering pass, alongside every existing backend test unmodified except where feature 013's
contract-shape assertions now also cover the two new fields. On the frontend, updated specs for
`AppointmentService`, `AppointmentsListComponent`, and the new filter controls pass, alongside the
full existing suite. Stylelint reports no hardcoded-color violations in any new styling.
