# Quickstart: Consistent Material Design Theme Across the Web App

Validates this feature end-to-end against the acceptance scenarios in `spec.md`. This feature is
frontend-only (no backend/API/data changes — see `plan.md`), so no `data-model.md` or `contracts/`
exist for it; this guide is the sole verification artifact.

## Prerequisites (local dev/test)

- Node/npm and the Angular CLI already installed (per feature 001's setup).
- The backend MUST be running to reach most screens: every route except `/login` is guarded
  (`roleGuard`/`authGuard` in `app.routes.ts`) and redirects to `/login` without a real, logged-in
  session — there is no way to view the theme on those screens without a live session.

## Setup

1. Start the backend per feature 001's quickstart (local PostgreSQL running, `./gradlew bootRun`
   from `modules/appointment-scheduler-backend`).
2. From `modules/appointment-scheduler-web-ui`, run `npm install` (picks up the new Stylelint dev
   dependency added by this feature) then `ng serve`.
3. Open the app at the local dev URL Angular CLI prints (e.g. `http://localhost:4200`) and log in
   as the seeded System Admin (`admin@appointmentscheduler.local` / `ChangeMe123!`, per feature
   001's quickstart) to reach the System-Admin-gated routes (`/clinics`, `/clinics/new`). To reach
   the Clinic-Admin-gated routes (`/doctors`, `/patients`, `/clinic-admins/new`, `/change-password`)
   and the Patient-gated route (`/my-clinics`), onboard a Clinic (which creates its first Clinic
   Admin) as the System Admin, then log in as that Clinic Admin; onboard a Patient from there to
   reach `/my-clinics` as that Patient.

## Scenario 1 — Consistent look and feel across every screen (User Story 1)

1. Navigate to each of the application's routes: `/login`, `/clinics`, `/clinics/new`, `/doctors`,
   `/doctors/new`, `/patients`, `/patients/new`, `/my-clinics`, `/clinic-admins/new`,
   `/change-password` (role guards may require logging in first — use the seeded System Admin or a
   Clinic Admin per feature 001's quickstart to reach role-gated routes).
2. On each screen, visually compare the primary color, typography, spacing, and component styling
   (buttons, form fields, cards) against the login screen — **expect** they all look drawn from the
   same theme, with no screen using a different accent color, font, or button style.

## Scenario 2 — Style-drift guard (FR-001, FR-002, FR-003, SC-001, SC-003)

1. From `modules/appointment-scheduler-web-ui`, run the Stylelint check (e.g. `npm run stylelint`)
   — **expect** zero violations against the current codebase.
2. Temporarily add a hardcoded color (e.g. `color: #ff0000;`) to any component's inline styles or a
   `.scss` file, then re-run the same command — **expect** it to fail with a violation pointing at
   that declaration. Revert the temporary change afterward.
3. Add a trivial new component built only from standard Angular Material components (e.g. a
   `mat-card` with a `mat-flat-button`) with zero custom CSS, and view it in the running app —
   **expect** it to visually match the rest of the application with no additional styling code
   required (SC-003).

## Scenario 3 — Accessible contrast and interaction states (User Story 2, FR-004, FR-005)

1. With the app running, open Chrome DevTools' Lighthouse panel, run an Accessibility audit against
   each screen listed in Scenario 1 — **expect** no color-contrast findings.
2. On any onboarding form, submit invalid input to trigger the inline error message (the `<p
   role="alert">` shown above the submit button) — **expect** the error text to render in the
   theme's error color (Material's system error token), not default/unstyled text.
3. Tab through a form's fields and buttons with the keyboard, and hover each button with the mouse
   — **expect** focus and hover states to render with the same visual treatment (outline/ripple/
   color shift) on every screen, since they come from the shared Material theme rather than
   per-screen styling.

## Out of scope for this quickstart

New business functionality, backend changes, and dark-mode/user-selectable theming are not part of
this feature (see `spec.md` Assumptions) and are not exercised here.
