# Quickstart: Validating Past-Due Appointment Alerts

This guide is a repeatable, manual validation checklist for confirming past-due appointment alerts
work end-to-end for both affected roles. It does not duplicate the design decisions in
`research.md`/`data-model.md` — it only documents how to set up data and check the result.

## Prerequisites

- Java 25 + Gradle wrapper (`./gradlew.bat`), matching `modules/appointment-scheduler-backend`
- Node.js + npm, matching `modules/appointment-scheduler-web-ui/package.json`'s `packageManager`
- PostgreSQL running locally with the existing dev database/migrations applied
- A seeded Clinic Admin login and a seeded Doctor login for the same clinic
- At least one SCHEDULED appointment whose `date` is in the past for each role being tested — the
  existing booking flow only allows booking future dates, so create one directly against the
  database for this manual check, e.g.:

  ```sql
  -- Adjust doctor_id/patient_id/clinic_id to match seeded data; any past date/time works.
  INSERT INTO appointments (id, clinic_id, doctor_id, patient_id, date, start_time, duration_minutes, state, created_at)
  VALUES (gen_random_uuid(), '<clinic-id>', '<doctor-id>', '<patient-id>', CURRENT_DATE - INTERVAL '3 days', TIME '09:00', 30, 'SCHEDULED', now());
  ```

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

## Scenario 1: A past-due appointment appears on the dashboard, clearly flagged (SC-001, SC-004)

1. Log in as the Clinic Admin (or Doctor) whose appointment you backdated above.
2. **Expected**: an "Overdue appointments" section appears above "Today's appointments," listing
   the backdated appointment.
3. Hover over the alert icon beside it.
4. **Expected**: a tooltip reading exactly "This appointment is past due, mark as complete or
   cancelled" appears.
5. Repeat as the other role (Doctor if you tested Clinic Admin first, or vice versa) using an
   appointment scoped to that role.

## Scenario 2: Today's and future appointments are never flagged (Acceptance Scenario 5)

1. On the same dashboard, confirm any appointment dated today (or in the future, if one happens to
   also be loaded) shows no alert icon and does not appear in the "Overdue appointments" section.

## Scenario 3: Resolving a past-due appointment live, without a reload (SC-002, SC-003)

1. From the "Overdue appointments" section, select Complete on the backdated appointment.
2. **Expected**: a success confirmation appears, and the appointment immediately disappears from
   "Overdue appointments" — no page reload needed to see it gone.
3. Repeat the setup step to create a second backdated appointment; this time select Cancel instead.
4. **Expected**: same immediate removal, with its own success confirmation.

## Scenario 4: The section disappears entirely once nothing is overdue (Edge Cases, Acceptance Scenario 6)

1. After resolving every backdated appointment for a given role (Scenario 3), reload that role's
   dashboard.
2. **Expected**: no "Overdue appointments" section appears at all — the dashboard looks exactly as
   it did before this feature, showing only "Today's appointments" (or its own empty state).

## Scenario 5: Sort order with multiple past-due appointments (FR-009)

1. Create two backdated appointments for the same role at different past dates (e.g., 5 days ago
   and 1 day ago).
2. **Expected**: the 5-days-ago appointment appears above the 1-day-ago one — most overdue first.

## Scenario 6: A Patient's dashboard is unaffected

1. Log in as a Patient with a past SCHEDULED appointment of their own (if any exist in seed data).
2. **Expected**: no "Overdue appointments" section, alert icon, or Complete/Cancel action appears
   anywhere on the Patient dashboard — this feature does not touch the Patient experience.

## Scenario 7: Automated gates still pass

```bash
cd modules/appointment-scheduler-web-ui
npm test
npm run stylelint
```

**Expected outcome**: `date-utils.spec.ts`'s new `isPastDue` cases pass, alongside updated
`clinic-admin-home.component.spec.ts`/`doctor-home.component.spec.ts` specs; the full existing
frontend suite continues to pass unchanged. Stylelint reports no hardcoded-color violations in any
new styling. No backend test run is needed for this feature — nothing on the backend changed.
