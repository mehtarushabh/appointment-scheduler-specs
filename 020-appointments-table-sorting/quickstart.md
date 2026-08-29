# Quickstart: Validating Appointments Table Sorting

A repeatable, manual validation checklist for this feature end-to-end. It does not duplicate the
design decisions in `research.md`/`data-model.md` or the contract in
`contracts/appointment-sorting-api.yaml` — it only documents how to run and check the result.

## Prerequisites

- Java 25 + Gradle wrapper (`./gradlew.bat`), matching `modules/appointment-scheduler-backend`
- Node.js + npm, matching `modules/appointment-scheduler-web-ui`
- PostgreSQL running locally with the existing migrations applied and, ideally, the bulk seed data
  (more than one page's worth of appointments for one clinic, so a sort's effect is visible across
  more than one page)
- A seeded Clinic Admin, Doctor, and Patient login

## Setup

```bash
cd modules/appointment-scheduler-backend
./gradlew.bat bootRun
```

```bash
cd modules/appointment-scheduler-web-ui
npm start
```

**Reminder**: stop both dev servers once validation is complete.

## Scenario 1: Clicking a column heading sorts ascending, then descending (Acceptance Scenarios 1-2)

1. Log in as a Clinic Admin and open Appointments.
2. Click the "Status" heading.
3. **Expected**: the list immediately reorders by Status ascending — no separate action needed —
   and the heading shows an ascending indicator.
4. Click "Status" again.
5. **Expected**: the list reverses to Status descending, and the indicator flips accordingly.

## Scenario 2: Clicking a different column switches the active sort (Acceptance Scenario 3)

1. From Scenario 1 (Status is the active sort), click the "Doctor" heading.
2. **Expected**: the list now sorts by Doctor name ascending; the Status heading's indicator is
   gone — only one column is ever the active sort at a time.

## Scenario 3: Date and Time share one sort (Acceptance Scenarios 4-5)

1. Click the "Date" heading.
2. **Expected**: the list sorts ascending by date, and for appointments on the same date, by time
   — both the "Date" and the "Time" headings show the same ascending indicator.
3. Click the "Time" heading (not Date).
4. **Expected**: the sort reverses to descending — clicking either heading toggles the one shared
   Date/Time sort; it is not possible to sort by time alone, ignoring date.

## Scenario 4: The active sort is visible without clicking (Acceptance Scenario 6)

1. With any sort active from a prior scenario, look at the column headings without clicking
   anything.
2. **Expected**: exactly one indicator (or, for Date/Time, both headings) is visible, showing which
   column and which direction is currently active.

## Scenario 5: Sorting is correct across the entire result set, not just one page (Acceptance Scenario 7)

1. As a Clinic Admin whose clinic has more than 50 matching appointments (more than one page),
   click "Patient" to sort ascending by patient name.
2. Using the network tab, confirm the request sent a `sortBy: "PATIENT_NAME"` (and no
   `sortDirection`, or `"ASC"`).
3. Page forward to the second page.
4. **Expected**: the first patient name on page 2 is alphabetically after the last patient name on
   page 1 — the sort is correct across the whole filtered set, not reset or re-scoped per page.

## Scenario 6: A filter change preserves the active sort (Acceptance Scenario 8)

1. With a sort active (e.g., Doctor ascending), change the Status filter to a specific value.
2. **Expected**: the list re-filters as expected, and remains sorted by Doctor ascending — the
   filter change did not reset the sort back to the default.

## Scenario 7: Role-appropriate columns only (Edge Cases)

1. Log in as a Patient (whose table has no "Patient" column) and open Appointments.
2. **Expected**: there is no "Patient" heading to click at all — only Doctor, Date, Time, and
   Status are sortable, matching the columns actually shown.

## Scenario 8: Empty results — adversarial (Edge Cases)

1. As any role, set filters narrow enough that no appointment matches (e.g., a future date range
   with nothing scheduled).
2. Click any column heading.
3. **Expected**: the existing "no appointments match the current filters" message is shown,
   unchanged — no error.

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

**Expected outcome**: new `AppointmentServiceTest`/`AppointmentControllerIT` cases covering
`sortBy`/`sortDirection` for all four `AppointmentSortField` values (including that `DATE_TIME`
behaves identically regardless of which of the two columns "chose" it) pass, alongside every
existing test unmodified. On the frontend, updated `AppointmentsListComponent` specs pass alongside
the full existing suite. Stylelint reports no hardcoded-color violations in any new styling (the
sort-direction indicator reuses this app's existing icon library and color tokens).
