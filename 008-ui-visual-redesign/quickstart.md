# Quickstart: Validating the UI Visual Redesign & Restyling

This guide is a repeatable, manual validation checklist for confirming the restyle matches the
reference mockups and introduces no functional regressions. It does not duplicate the design
decisions in `research.md` or the requirements in `spec.md` — it only documents how to run and
check the result.

## Prerequisites

- Node.js + npm installed, matching `modules/appointment-scheduler-web-ui/package.json`'s
  `packageManager` (`npm@11.16.0`)
- Dependencies installed: `npm install` in `modules/appointment-scheduler-web-ui`
- The backend (`modules/appointment-scheduler-backend`) running and reachable per
  `proxy.conf.json`, so the restyled screens render with real data (an empty/loading state is a
  valid but incomplete check — see Scenario 6)
- The seven reference mockup screenshots/HTML files supplied with this feature, open side-by-side
  for comparison

## Setup

```bash
cd modules/appointment-scheduler-web-ui
npm install
npm start
```

`npm start` runs `ng serve`. Open the printed local URL (typically `http://localhost:4200`) in a
browser.

**Reminder**: stop this dev server (`Ctrl+C`) once validation is complete — do not leave it running
in the background, per the project's Development Workflow & Quality Gates.

## Scenario 1: Mocked screens match the reference layout (User Stories 1-3)

For each of the following, open the screen in the running app and compare side-by-side against its
reference mockup:

1. Login screen (`core/login`) vs. `login.html` screenshot.
2. Clinic onboarding form (`onboarding/clinic-onboarding`) vs. `clinicOnboarding.html` screenshot.
3. Clinic settings (`onboarding/clinic-onboarding/clinic-settings`) vs. `clinicSettingsScreen.html`
   screenshot.
4. Doctors list (`onboarding/doctor-onboarding`) vs. `doctor.html` screenshot.
5. Patients list (`onboarding/patient-onboarding`) vs. `patient.html` screenshot.
6. Schedule appointment (`scheduling/book-appointment`) vs. `scheduleAppointment.html` screenshot.
7. System admin clinics dashboard (`home/system-admin-home`) vs. `systemAdminDashboard.html`
   screenshot.

**Expected outcome**: layout, spacing, card/section treatment, and typography visually match each
mockup (per research.md #1-#4). Colors remain the app's existing Azure/Blue theme, not the mockups'
exact blue hex values (research.md #1) — this is expected and correct, not a defect.

## Scenario 2: Extrapolated screens are consistent (User Story 4)

Open each of the following (no mockup was supplied) and confirm it visually follows the pattern of
its closest mocked analog rather than the old plain styling:

- Change password (`core/change-password`) → should follow the login/onboarding form pattern.
- Doctor onboarding form, patient onboarding form, clinic-admin onboarding form → onboarding form
  pattern.
- Doctor home, patient home, clinic-admin home dashboards → list/dashboard pattern.
- Appointments list (`scheduling/appointments`) → list pattern.
- Doctor schedule (`scheduling/doctor-schedule`) → dashboard pattern.
- Add-doctor, add-patient, add-leave dialogs → onboarding form pattern.

## Scenario 3: No functional regressions

For each restyled screen, exercise its existing behavior and confirm the outcome is unchanged from
before the restyle:

1. Log in with valid/invalid credentials — same success/error behavior as before.
2. Submit the clinic onboarding form with valid/invalid data — same validation and success
   behavior.
3. Save clinic profile and working hours on the settings screen — same persistence behavior.
4. Add a doctor / add a patient via their dialogs — same creation behavior; new rows appear in the
   respective list.
5. Book an appointment end-to-end (select doctor → date → duration → start time → confirm) — same
   booking outcome.
6. On the doctors/patients/system-admin lists: confirm the sort-icon and pagination chrome (where
   present) is visual only — clicking a sort icon or a pagination control does not need to (and per
   research.md #5, does not) resort or repage the data, since no such behavior exists in the app
   today. This is expected — do not treat it as a defect.

## Scenario 4: Accessibility and responsive behavior preserved

1. Run Chrome DevTools' Lighthouse accessibility audit (or the Elements panel's contrast checker)
   against each restyled screen and confirm WCAG 2.1 AA color-contrast still passes (same method
   as feature 002-frontend-material-theme's quickstart).
2. Using the browser's device toolbar, check each restyled screen at ~375px (mobile), ~768px
   (tablet), and ~1280px+ (desktop) widths and confirm layout remains usable (no overlapping
   content, no horizontal scroll on non-table screens) — same or better than before the restyle.

## Scenario 5: Automated gates still pass

```bash
cd modules/appointment-scheduler-web-ui
npm test
npm run stylelint
```

**Expected outcome**: all existing component specs pass (updated where template structure changed,
per research.md #7); Stylelint reports no hardcoded color violations, confirming the restyle
introduced no colors outside the shared theme's `--mat-sys-*`/`--app-sys-*` custom properties.

## Scenario 6: Empty and loading states remain usable

For a list screen (e.g., doctors list) with zero rows, and while data is loading, confirm the
screen still renders a readable, on-theme message (matching the existing "No doctors onboarded
yet." pattern) rather than a broken or empty-looking layout.
