# Quickstart: Validating Home Dashboard Scoping & Appointments Tab Split

This guide is a repeatable, manual validation checklist for confirming the new dashboard scoping and
Appointments tab split. It does not duplicate the design decisions in `research.md` or the
requirements in `spec.md` — it only documents how to run and check the result.

## Prerequisites

- Node.js + npm installed, matching `modules/appointment-scheduler-web-ui/package.json`'s
  `packageManager` (`npm@11.16.0`)
- Dependencies installed: `npm install` in `modules/appointment-scheduler-web-ui`
- The backend (`modules/appointment-scheduler-backend`) running and reachable per
  `proxy.conf.json`
- Test data (via the database or the app itself) covering, for at least one Clinic Admin's clinic,
  one Doctor, and one Patient: appointments dated today, in the future beyond today, and in the past
  — with a mix of SCHEDULED, CANCELLED, and COMPLETED states

## Setup

```bash
cd modules/appointment-scheduler-web-ui
npm install
npm start
```

`npm start` runs `ng serve`. Open the printed local URL in a browser.

**Reminder**: stop this dev server (`Ctrl+C`) once validation is complete — do not leave it running
in the background, per the project's Development Workflow & Quality Gates.

## Scenario 1: Clinic Admin home shows only today's scheduled appointments

1. Log in as a Clinic Admin whose clinic has appointments scheduled today, tomorrow, and last week
   (some cancelled/completed).
2. **Expected**: the home dashboard's heading reads "Today's appointments"; only today's
   still-scheduled appointments appear; nothing from other days, and no separate past/completed
   section, appears on this screen.
3. Repeat with a clinic that has zero appointments scheduled today (regardless of other days).
4. **Expected**: a clear empty-state message is shown instead of an empty grid.

## Scenario 2: Doctor home shows only their own today's scheduled appointments

Same as Scenario 1, logged in as a Doctor with a mix of their own appointments across different days
and states. Confirm only their own today's scheduled appointments appear, under the same "Today's
appointments" heading.

## Scenario 3: Patient home shows the next 7 days, not a fixed count

1. Log in as a Patient with scheduled appointments both within the next 7 days and further out.
2. **Expected**: only the within-7-days ones appear on the home dashboard, however many that is (not
   capped to a fixed number as before).
3. Confirm an appointment dated exactly 6 days from today (the 7th day, inclusive of today) is
   included, and one dated 7 days from today (the 8th day) is not.

## Scenario 4: Appointments tab shows two tables, uniformly per role

For each of a Clinic Admin, a Doctor, and a Patient (each with a mix of scheduled and
cancelled/completed appointments):

1. Open the Appointments tab.
2. **Expected**: a first table lists only scheduled appointments; a second table, titled "Past
   appointments," lists only cancelled/completed ones, below the first.
3. **Expected** (Clinic Admin/Doctor only): Cancel/Complete actions appear only in the first
   (scheduled) table's rows; the "Past appointments" table has no action buttons at all.
4. **Expected** (Patient): neither table shows a "Patient" column or any row actions, consistent
   with the existing role-scoped column behavior.
5. With an empty scheduled table or an empty past table (or both), confirm each shows its own clear
   empty-state message rather than an empty grid or a missing section.

## Scenario 5: Cancel/Complete moves a row between tables live

1. As a Clinic Admin or Doctor, from the scheduled table, cancel or complete a SCHEDULED appointment.
2. **Expected**: without reloading the page, that row disappears from the scheduled table and
   appears in the "Past appointments" table with its updated status.

## Scenario 6: Automated gates still pass

```bash
cd modules/appointment-scheduler-web-ui
npm test
npm run stylelint
```

**Expected outcome**: the full suite passes, including the new/updated specs for `date-utils`,
`ClinicAdminHomeComponent`, `DoctorHomeComponent`, `PatientHomeComponent`, and
`AppointmentsListComponent`; Stylelint reports no hardcoded-color violations from any styling
changes.
