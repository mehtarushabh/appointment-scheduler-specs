# Quickstart: Validating the Global API Loading Indicator

This guide is a repeatable, manual validation checklist for confirming the loading overlay behaves
correctly across the app. It does not duplicate the design decisions in `research.md` or the
requirements in `spec.md` — it only documents how to run and check the result.

## Prerequisites

- Node.js + npm installed, matching `modules/appointment-scheduler-web-ui/package.json`'s
  `packageManager` (`npm@11.16.0`)
- Dependencies installed: `npm install` in `modules/appointment-scheduler-web-ui`
- The backend (`modules/appointment-scheduler-backend`) running and reachable per
  `proxy.conf.json`, so requests actually round-trip to a server
- Browser DevTools available, to throttle the network (Chrome DevTools' Network tab → "Slow 3G" or
  similar), since on a fast local connection most requests resolve too quickly to visually confirm
  the overlay's appearance/disappearance by eye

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

## Scenario 1: Overlay appears and disappears around a single request

1. With the Network tab throttled to a slow profile, open the login screen and submit valid
   credentials.
2. **Expected**: the moment the request is sent, a dimmed, full-screen overlay appears with a
   spinning Font Awesome spinner centered on it; the rest of the page is not clickable while it's
   visible.
3. **Expected**: the instant the login response arrives, the overlay disappears and the app
   navigates to `/home` as it did before this feature (no change to existing behavior beyond the
   overlay itself).

## Scenario 2: Overlay disappears on a failed request too

1. Still throttled, submit invalid login credentials.
2. **Expected**: the overlay appears while the request is in flight, then disappears the instant the
   (failed) response arrives — the existing "Invalid email or password." error message still
   appears exactly as it did before this feature.

## Scenario 3: No flicker across overlapping requests

1. Navigate to a screen that fires more than one request at once (e.g., the schedule-appointment
   screen loads clinics and, once a clinic/doctor is picked, working hours and available slots in
   quick succession).
2. **Expected**: the overlay stays continuously visible from the first request's start until the
   last of them finishes — it must not visibly flash off and back on between the individual
   requests completing.

## Scenario 4: The overlay never gets stuck

1. Start a throttled request (e.g., submit a form), then immediately navigate to a different route
   before it resolves (e.g., click a nav link).
2. **Expected**: the overlay does not remain stuck on-screen on the new page — it disappears once
   the abandoned request's underlying HTTP call resolves or is cancelled.

## Scenario 5: Every page is covered

Spot-check a representative page in each area of the app while throttled, confirming the overlay
appears for each one's own requests: login, clinic onboarding form, clinic settings, doctors list,
patients list, schedule-appointment, and the system admin dashboard. This does not need to be
exhaustive across every single screen, since the mechanism (a shared HTTP interceptor) applies
identically everywhere — a handful of screens across different areas of the routing tree is enough
to confirm the interceptor is wired correctly at the app level rather than confirming it screen by
screen.

## Scenario 6: Automated gates still pass

```bash
cd modules/appointment-scheduler-web-ui
npm test
npm run stylelint
```

**Expected outcome**: `LoadingService`, `loadingInterceptor`, and `LoadingOverlayComponent` all have
passing specs (per plan.md's Testing section); the full existing suite continues to pass unchanged;
Stylelint reports no hardcoded-color violations in the new overlay's stylesheet.
