# Quickstart: Validating the Paginated Appointments API

This guide is a repeatable, manual validation checklist for confirming the new criteria/paging
mechanism works end-to-end, on both the home dashboards and the Appointments tab. It does not
duplicate the design decisions in `research.md`/`data-model.md` or the contract in
`contracts/appointment-search-api.yaml` — it only documents how to run and check the result.

## Prerequisites

- Java 25 + Gradle wrapper (`./gradlew.bat`), matching `modules/appointment-scheduler-backend`
- Node.js + npm, matching `modules/appointment-scheduler-web-ui/package.json`'s `packageManager`
- PostgreSQL running locally with the existing dev database/migrations applied, ideally with the
  bulk seed data (`V5__seed_bulk_test_data.sql`) so a clinic/doctor genuinely has many months of
  appointment history to test against
- A seeded Clinic Admin login, Doctor login, and Patient login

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

## Scenario 1: Home dashboards request only a small slice, not the whole history (SC-001, SC-002)

1. Using the browser's network tab, log in as a Clinic Admin whose clinic has months of
   appointment history and open their home dashboard.
2. **Expected**: exactly one request to `POST /api/v1/clinics/me/appointments/search`, with a body
   like `{"criteria":{"states":["SCHEDULED"],"dateOnOrBefore":"<today>"},"page":0,"size":100}` —
   not a request for the clinic's entire appointment list.
3. **Expected**: the dashboard still shows the same "Today's appointments" and "Overdue
   appointments" sections as before (features 010/012), and the dashboard visibly loads quickly
   even though the clinic has many months of history.
4. Repeat as a Doctor — same expected request shape, scoped to `POST /api/v1/me/appointments/search`.
5. Repeat as a Patient — **expected**: the request body's criteria instead reads
   `{"states":["SCHEDULED"],"dateOnOrAfter":"<today>","dateOnOrBefore":"<today+6>"}`, and the
   dashboard still shows the same upcoming-week view as before.

## Scenario 2: The Appointments tab pages at 50 records, fetching forward only on demand (US2)

1. As the same Clinic Admin, open the Appointments tab.
2. **Expected**: the Scheduled table shows at most 50 rows, with a paging control beneath it; if
   more than 50 SCHEDULED appointments exist, "Next" is available and a range indicator (e.g.
   "1-50 of 237") is shown.
3. Using the network tab, confirm only *one* `POST /api/v1/clinics/me/appointments/search` request
   (page 0, size 50, `states=[SCHEDULED]`) was made so far — the second page must not have been
   requested yet.
4. Select "Next."
5. **Expected**: a new request for page 1 (same criteria, size 50) fires only now, and the table
   updates to show the next 50 rows.
6. Select "Previous."
7. **Expected**: a request for page 0 fires again (or the previously-seen page is shown), returning
   to the first 50 rows.
8. Repeat Scenario 2 for the Past-appointments table, confirming its own, independent paging state
   and its own criteria (`states=[CANCELLED, COMPLETED]`).

## Scenario 3: The last page is clearly the end (Acceptance Scenario 4/5)

1. Page forward through the Scheduled table until the last page is showing.
2. **Expected**: "Next" (and "Last," if present) becomes unavailable.
3. Find a clinic/doctor/patient with 50 or fewer matching appointments in a given state.
4. **Expected**: opening that table shows everything on one page, with forward navigation
   unavailable from the very first load.

## Scenario 4: Resolving an appointment still updates the view immediately (FR-007)

1. From the Scheduled table's current page, select Complete or Cancel on a row.
2. **Expected**: exactly as before this feature, the row disappears from the Scheduled table
   immediately, with a success confirmation — no manual refresh needed.
3. From a home dashboard's "Overdue appointments" section, repeat the same check (feature 012's
   existing behavior, now running over the smaller, criteria-scoped fetch).

## Scenario 5: Automated gates still pass

```bash
cd modules/appointment-scheduler-backend
./gradlew.bat test
```

```bash
cd modules/appointment-scheduler-web-ui
npm test
npm run stylelint
```

**Expected outcome**: `AppointmentControllerIT`'s rewritten and new cases pass (covering the new
POST `.../search` contract, criteria filtering, and paging/clamping), alongside every other
existing backend test, unmodified. On the frontend, the updated `appointment.service.spec.ts`,
`appointments-list.component.spec.ts`, and the three home components' specs pass, alongside the
full existing suite. Stylelint reports no hardcoded-color violations in any new styling.
