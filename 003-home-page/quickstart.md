# Quickstart: Home Page

Validates this feature end-to-end against the acceptance scenarios in `spec.md`, using the new
`GET /me` endpoint in `contracts/home-page-api.yaml` (called right after login) and the existing
`GET /clinics` endpoint
from `appointment-scheduler-specs/001-foundation-user-onboarding/contracts/onboarding-api.yaml`. No
`data-model.md` exists for this feature — see `plan.md` for why (no new persisted data).

## Prerequisites (local dev/test)

- Local PostgreSQL running, backend and frontend installed, per Feature 001's quickstart.
- The backend MUST be running — every screen in this feature requires a real, logged-in session
  (there is no role-guarded screen reachable without one).

## Setup

1. From `modules/appointment-scheduler-backend`, run `./gradlew bootRun`.
2. From `modules/appointment-scheduler-web-ui`, run `ng serve`.
3. Open the app and log in as the seeded System Admin (`admin@appointmentscheduler.local` /
   `ChangeMe123!`, per Feature 001's quickstart).

## Scenario 1 — System Admin Home (User Story 1)

1. Log in as the System Admin — **expect** to land directly on `/home` (not `/login`), with a title
   bar reading "Appointment scheduler", a "Register new clinic" link, the admin's name with a
   dropdown at the right end, and a "Registered Clinics" table (columns: name, city, state).
2. If no clinics are registered yet, **expect** a clear empty-state message in the table area, then
   click "Register new clinic" — **expect** to be taken to the existing clinic-registration screen
   (`contracts/onboarding-api.yaml`'s `POST /clinics`) — register one clinic, then return to Home.
3. On the "Registered Clinics" table, click a clinic's row — **expect** it to expand in place,
   showing the clinic's full address, registered ID, and its clinic admin's full information —
   click it again — **expect** it to collapse. Expand two different rows at once — **expect** both
   to stay expanded independently.
4. Open the name dropdown — **expect** "Edit profile" and "Logout" items. Click "Logout" — **expect**
   the session to end and the app to return to `/login`.
5. While still logged out, navigate directly to `/home` — **expect** to be redirected to `/login`
   (no role-guarded page is reachable without a session).
6. Log back in as the System Admin, then navigate directly to `/login` — **expect** to be redirected
   straight back to `/home` rather than seeing the login form again (research.md #7).

## Scenario 2 — Clinic Admin Home (User Story 2)

1. As the System Admin from Scenario 1, onboard a Clinic (creating its first Clinic Admin), then log
   in as that Clinic Admin — **expect** to land on `/home` with the title bar showing the clinic's
   name (not "Appointment scheduler"), followed by Home, Doctors, Patients, and Appointments links,
   with Home visually distinguished as current.
2. Click "Doctors" — **expect** the existing Doctors screen for this clinic (`GET
   /clinics/{clinicId}/doctors`). Click "Home" to return, then click "Patients" — **expect** the
   existing Patients screen for this clinic.
3. Click "Appointments" — **expect** a clear "not yet available" page, not an error or a blank
   screen.
4. Hover each nav link — **expect** each to visibly darken while hovered.

## Scenario 3 — Doctor Home (User Story 3)

1. As the Clinic Admin from Scenario 2, onboard a Doctor, then log in as that Doctor — **expect** to
   land on `/home` with the title bar showing the same clinic's name, followed by Home, Patients,
   and Appointments links.
2. Click "Patients" — **expect** a "not yet available" page (this is a placeholder distinct from the
   Clinic Admin's real Patients screen, per research.md #6). Click "Appointments" — **expect** the
   same "not yet available" treatment as Scenario 2 step 3.

## Scenario 4 — Patient Home (User Story 4)

1. As the Clinic Admin from Scenario 2, onboard a Patient, then log in as that Patient — **expect**
   to land on `/home` with the title bar reading "Appointment scheduler" again, followed by Home,
   "Schedule appointment", and "Appointments" links.
2. Click "Schedule appointment" and separately "Appointments" — **expect** each to show a "not yet
   available" page.

## Cross-cutting checks

- **Persistent shell**: while logged in as any role, navigate to every reachable page for that role
  (e.g. Clinic Admin: Home, Doctors, Patients, Appointments) — **expect** the same title bar (title
  text, nav links, name dropdown) to remain present and correct on every one of them, per FR-001.
- **Theme conformance**: the title bar and its links use the shared Material theme from Feature 002
  (no hardcoded colors) — `npm run stylelint` in `modules/appointment-scheduler-web-ui` should still
  pass with zero violations after this feature's changes.
- **Login screen's title bar (FR-014)**: log out, then visit `/login` directly — **expect** the same
  title bar to appear, reading "Appointment scheduler", with no nav links and no user dropdown.
- **Visible and sticky (FR-015, FR-016)**: on any screen, **expect** the title bar to stand out with
  a strong background color rather than blending into the page. On a screen with enough content to
  scroll (e.g. the System Admin's Registered Clinics table with several clinics), scroll down —
  **expect** the title bar to stay pinned at the top of the viewport instead of scrolling away.

## Out of scope for this quickstart

Upcoming-appointment content on the Clinic Admin/Doctor/Patient home pages, and the real destination
pages behind every "not yet available" placeholder, are separate future features (per spec.md
Assumptions) and are not exercised here.
