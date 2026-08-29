# Quickstart: Validating User Preferences

Documents how to run and check the result — design decisions live in `research.md`/`data-model.md`,
the contract in `contracts/user-preferences-api.yaml`.

## Prerequisites

- Java 25 + Gradle wrapper, PostgreSQL with all migrations through `V19` already applied
- Node.js + npm
- A seeded account for any role that has at least one navigable page besides Home (e.g. a Clinic
  Admin, who sees Clinic settings/Doctors/Patients/Appointments)

## Setup

```bash
cd modules/appointment-scheduler-backend
./gradlew.bat bootRun
```

```bash
cd modules/appointment-scheduler-web-ui
npm start
```

Flyway applies `V20` automatically on `bootRun` startup — no separate migration step.

**Reminder**: stop both dev servers once validation is complete.

## Scenario 1: A user's first landing page is Home (FR-004, SC-003)

1. As any role who has never touched Preferences, open Edit Profile.
2. **Expected**: the new Preferences section shows "Default landing page" set to "Home page".
3. Log out and back in. **Expected**: lands on Home, same as before this feature existed.

## Scenario 2: Choosing and using a non-Home landing page (FR-002, FR-003, FR-005, SC-001, SC-002)

1. As a Clinic Admin, open Edit Profile → Preferences, open the dropdown.
2. **Expected**: it lists Home page plus exactly this role's own navigable pages (Clinic
   settings, Doctors, Patients, Appointments) — nothing from another role.
3. Choose "Appointments" and save.
4. Log out and back in. **Expected**: lands directly on the Appointments page, not Home.

## Scenario 3: The preference only acts at login (FR-006)

1. Continuing from Scenario 2 (already landing on Appointments), navigate to Patients from the nav
   bar, then refresh the page.
2. **Expected**: still on Patients after the refresh — the preference does not pull you back to
   Appointments outside of a fresh login.

## Scenario 4: A stale saved preference falls back to Home (FR-007, Edge Case)

1. As a user with a saved non-Home preference, have that value become invalid for their role (for
   this check, simulate directly: update the `preferences` column's stored value to a path that
   isn't one of the role's current navigable pages).
2. Log in. **Expected**: lands on Home page, not a broken page or a failed login.

## Scenario 5: Saving Preferences doesn't affect anything else (FR-008)

1. As a Doctor with a specialty and other Edit Profile sections already filled in, change only the
   Default landing page and save.
2. **Expected**: every other section (Basic Information, Specialty, Photo) still shows exactly
   what it did before — nothing else changed.

## Scenario 6: Automated gates still pass

```bash
cd modules/appointment-scheduler-backend
./gradlew.bat test
```

```bash
cd modules/appointment-scheduler-web-ui
npm test
npm run stylelint
```

**Expected outcome**: `UserPreferencesControllerIT` covers Scenarios 1, 2, and 4 at the API level;
`login.component.spec.ts` and `preferences-section.component.spec.ts` cover Scenarios 2 and 3 at
the component level. Every existing test touching `AppShellComponent`'s nav links still passes
after the `shared/nav-links.ts` extraction, asserting the same behavior through the new import.
