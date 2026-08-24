# Quickstart: Validating Clickable Row Hover Affordance & Leave Button Placement

A repeatable, manual validation checklist for this feature end-to-end. Real cursor rendering and
real flexbox layout aren't observable through this app's jsdom-based component tests (research.md
#4), so this quickstart — not an automated test — is the actual verification for both parts of
this feature, consistent with this project's Testing Standards for layout/visual concerns.

## Prerequisites

- Node.js + npm, matching `modules/appointment-scheduler-web-ui/package.json`
- A seeded Clinic Admin, Doctor, and System Admin login (this feature makes no backend change, so
  any already-seeded accounts work)

## Setup

```bash
cd modules/appointment-scheduler-web-ui
npm install
npm start
```

**Reminder**: stop the dev server once validation is complete — do not leave it running in the
background, per the project's Development Workflow & Quality Gates.

## Scenario 1: Cursor changes on every currently-clickable table (User Story 1, SC-001)

1. Log in as a Clinic Admin, open Patients, and hover over any patient's row (not a button — the
   row itself).
2. **Expected**: the cursor becomes a pointer/hand for as long as it's over the row.
3. Repeat as a Doctor on their own Patients screen, as a Clinic Admin on Doctors, and as a System
   Admin on the Home screen's Registered Clinics table.
4. **Expected**: the same pointer/hand cursor in all three.
5. Click a row in each. **Expected**: it still expands to show the same detail it already did
   before this feature — nothing about the click behavior itself changed.

## Scenario 2: Cursor does not change on non-clickable tables (User Story 1, SC-002) — adversarial

1. As a Clinic Admin or Doctor, open Appointments and hover over a row in either table (not the
   Cancel/Complete buttons — the row itself).
2. **Expected**: the ordinary default cursor — no change.
3. As a Doctor, open My Schedule and hover over a row in either the Upcoming or Past leave table.
4. **Expected**: the ordinary default cursor — no change, since these rows have never had a click
   behavior.

## Scenario 3: "Add leave" sits beside the "My schedule" heading (User Story 2, SC-003)

1. Log in as a Doctor and open My Schedule.
2. **Expected**: the "Add leave" button appears on the same line as the "My schedule" heading, at
   the right side of the page — not on its own line beneath the heading.
3. Click it. **Expected**: it opens the same add-leave action it already did before this feature.

## Scenario 4: Automated gates still pass

```bash
cd modules/appointment-scheduler-web-ui
npm test
npm run stylelint
```

**Expected outcome**: the existing suite for `patient-list.component`,
`doctor-patient-list.component`, `doctor-list.component`, and `system-admin-home.component` passes
unchanged, plus one new assertion per component confirming its clickable row carries the
`app-clickable-row` class. `doctor-schedule.component`'s existing suite passes unchanged — this
feature adds no new logic to that component, only a style. Stylelint reports zero hardcoded-color
violations (this feature introduces no color of any kind, only a cursor property and a flex
layout).
