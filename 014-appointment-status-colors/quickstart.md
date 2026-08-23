# Quickstart: Validating Color-Coded Appointment Status

This guide is a repeatable, manual validation checklist for confirming appointment status colors
render correctly. It does not duplicate the design decisions in `research.md`/`data-model.md` — it
only documents how to run and check the result.

## Prerequisites

- Node.js + npm, matching `modules/appointment-scheduler-web-ui/package.json`'s `packageManager`
- The backend running with seeded data that includes at least one CANCELLED, one COMPLETED, and
  one SCHEDULED appointment for the same clinic/doctor/patient you'll log in as (the bulk seed
  data, `V5__seed_bulk_test_data.sql`, already has all three once a few appointments have been
  resolved via Complete/Cancel)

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

## Scenario 1: Each status renders in its own color (Acceptance Scenarios 1-3)

1. Log in as a Clinic Admin (or Doctor) and open the Appointments tab.
2. In the Scheduled table, confirm every row's status word ("SCHEDULED") appears in the
   application's normal text color — unchanged from before this feature.
3. In the Past appointments table, confirm every CANCELLED row's status word appears in red, and
   every COMPLETED row's status word appears in green.
4. Repeat as a Patient — the same coloring applies to their own appointments.

## Scenario 2: Only the word is colored, never the row (clarification)

1. On any CANCELLED or COMPLETED row, visually confirm the patient name, doctor name, date, and
   time cells are all still rendered in the normal text color — only the status word itself is red
   or green.
2. Confirm no row has a colored or tinted background.

## Scenario 3: A status change updates its color live (Acceptance Scenario 4)

1. From the Scheduled table, select Complete (or Cancel) on a row.
2. **Expected**: exactly as before this feature, the row disappears from the Scheduled table
   immediately (feature 013). The next time the Past-appointments table shows that appointment
   (its own next page load), its status word appears in the matching new color.

## Scenario 4: Automated gates still pass

```bash
cd modules/appointment-scheduler-web-ui
npm test
npm run stylelint
```

**Expected outcome**: the new `appointment-status-utils.spec.ts` passes, alongside the updated
`appointments-list.component.spec.ts` cases and the full existing suite, unchanged. Stylelint
reports no hardcoded-color violations in the new `.app-status-cancelled`/`.app-status-completed`
rules (both reuse existing CSS custom properties). No backend test run is needed for this feature
— nothing on the backend changed.
