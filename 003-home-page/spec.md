# Feature Specification: Home Page

**Feature Branch**: `003-home-page`

**Created**: 2026-08-19

**Status**: Draft

**Input**: User description: "Feature APP-3: Home Page. This is the home page that should appear after the user logs in. This will be different for different types of users. Common styling: a persistent title bar with role-based navigation links (first link always \"Home\", visually distinguished as current), hover feedback on links, and a user-name dropdown (Edit profile, Logout) at the right end. System Admin sees a \"Register new clinic\" link and a \"Registered Clinics\" table (name, city, state) with expandable rows showing full clinic and clinic-admin detail. Clinic Admin sees the clinic name as the title and Doctors/Patients/Appointments links. Doctor sees the clinic name as the title and Patients/Appointments links. Patient sees \"Appointment scheduler\" as the title and Schedule appointment/Appointments links. Upcoming-appointments content on non-System-Admin home pages is deferred until the Appointments feature exists."

## User Scenarios & Testing *(mandatory)*

### User Story 1 - System Admin reviews and manages registered clinics from Home (Priority: P1)

As a System Admin, immediately after logging in I land on a Home page with a persistent title bar
("Appointment scheduler"), my name with a dropdown (Edit profile, Logout), a "Register new clinic"
link, and a "Registered Clinics" table showing every clinic's name, city, and state — so I can see
the whole system's clinics at a glance and drill into any one of them without leaving the page.

**Why this priority**: This is the most complete, most immediately valuable home page described —
it turns the System Admin's very first screen after login into a working control point for the
one thing they're responsible for (clinics), reusing the clinic-registration flow that already
exists.

**Independent Test**: Log in as a System Admin and confirm the title bar, user dropdown, "Register
new clinic" link, and "Registered Clinics" table all appear and work — including expanding a row to
see full clinic and clinic-admin detail — without needing any other role's home page to exist.

**Acceptance Scenarios**:

1. **Given** a System Admin has just logged in, **When** the Home page loads, **Then** they see a
   title bar reading "Appointment scheduler", a "Register new clinic" link, their name with a
   dropdown at the right end, and a "Registered Clinics" table listing every clinic's name, city,
   and state.
2. **Given** the System Admin is on the Home page, **When** they click "Register new clinic",
   **Then** they are taken to the existing clinic-registration screen.
3. **Given** the "Registered Clinics" table is showing, **When** the System Admin clicks a clinic's
   row, **Then** that row expands in place to show the clinic's full details together with its
   clinic admin's information, without navigating away from the Home page.
4. **Given** the System Admin opens the name dropdown, **When** they click "Logout", **Then** their
   session ends and they are returned to the login screen.
5. **Given** nobody is logged in yet, **When** the login screen loads, **Then** the same title bar
   appears, reading "Appointment scheduler", with no navigation links and no user dropdown; it stays
   visible at the top of the screen even if the page is scrolled.

---

### User Story 2 - Clinic Admin reaches their clinic's sections from Home (Priority: P2)

As a Clinic Admin, immediately after logging in I land on a Home page whose title bar shows my
clinic's name, my name with a dropdown, and links to Doctors and Patients — so I can get to the
people I manage without hunting for them.

**Why this priority**: Depends on the same shared title-bar shell as User Story 1, and its two
real destinations (Doctors, Patients) reuse screens that already exist, making it the next most
immediately valuable role after System Admin.

**Independent Test**: Log in as a Clinic Admin and confirm the title bar shows the clinic's name,
the Doctors and Patients links take them to the existing respective screens, and the Appointments
link and user dropdown behave as specified — independent of any other role's home page.

**Acceptance Scenarios**:

1. **Given** a Clinic Admin has just logged in, **When** the Home page loads, **Then** the title
   bar shows their clinic's name, followed by Home, Doctors, Patients, and Appointments links, with
   Home visually marked as the current page.
2. **Given** the Clinic Admin is on the Home page, **When** they click "Doctors" or "Patients",
   **Then** they are taken to the existing respective screen for their clinic.
3. **Given** the Clinic Admin is on the Home page, **When** they click "Appointments", **Then**
   they see a page indicating that feature is not yet available (no dedicated Appointments feature
   exists yet).

---

### User Story 3 - Doctor reaches their sections from Home (Priority: P3)

As a Doctor, immediately after logging in I land on a Home page whose title bar shows my clinic's
name, my name with a dropdown, and links to Patients and Appointments — so I have a starting point
even though those destination pages aren't fully built yet.

**Why this priority**: Establishes the Doctor role's first-ever reachable page (no Doctor-facing
page exists before this feature), but its two links are placeholders until later features build
their real destinations, making it lower value than User Stories 1–2 for now.

**Independent Test**: Log in as a Doctor and confirm the title bar shows the clinic's name, the
Home link is current, and the Patients/Appointments links each lead to a "not yet available" page
rather than an error or blank screen — independent of any other role's home page.

**Acceptance Scenarios**:

1. **Given** a Doctor has just logged in, **When** the Home page loads, **Then** the title bar
   shows their clinic's name, followed by Home, Patients, and Appointments links, with Home
   visually marked as the current page.
2. **Given** the Doctor is on the Home page, **When** they click "Patients" or "Appointments",
   **Then** they see a page indicating that feature is not yet available.

---

### User Story 4 - Patient reaches their sections from Home (Priority: P4)

As a Patient, immediately after logging in I land on a Home page whose title bar reads "Appointment
scheduler", shows my name with a dropdown, and links to Schedule appointment and Appointments — so
I have a consistent starting point even though scheduling isn't built yet.

**Why this priority**: Both of this role's links are placeholders until later features (Scheduling,
Appointments) are built, so it delivers the least immediate value of the four roles, though it
completes the feature's shared shell across every role.

**Independent Test**: Log in as a Patient and confirm the title bar reads "Appointment scheduler",
the Home link is current, and the Schedule appointment/Appointments links each lead to a "not yet
available" page — independent of any other role's home page.

**Acceptance Scenarios**:

1. **Given** a Patient has just logged in, **When** the Home page loads, **Then** the title bar
   reads "Appointment scheduler", followed by Home, "Schedule appointment", and "Appointments"
   links, with Home visually marked as the current page.
2. **Given** the Patient is on the Home page, **When** they click "Schedule appointment" or
   "Appointments", **Then** they see a page indicating that feature is not yet available.

---

### Edge Cases

- What happens when a System Admin has zero registered clinics? The table area shows a clear empty
  state (e.g., "No clinics registered yet") instead of an empty or missing table.
- What happens when a Clinic Admin's or Doctor's clinic name is unavailable (e.g., failed to load)?
  The title bar shows a sensible fallback rather than breaking the bar's layout or leaving it blank.
- What happens if a user clicks the currently-active "Home" link again? They stay on the Home page;
  nothing breaks or reloads unnecessarily.
- What happens when multiple clinic rows are expanded at once? Each row expands and collapses
  independently of the others.
- What happens when a user without a completed profile opens "Edit profile"? Nothing is required to
  happen yet — this feature only needs the menu item to be present, not functional.
- What happens on a role whose nav links are all placeholders (Doctor, Patient) if the user
  bookmarks or is linked to a placeholder page directly? They still see the persistent title bar and
  the "not yet available" message, not a broken page.
- What happens on the login screen, before anyone is logged in? The title bar still appears
  (reading "Appointment scheduler"), but with no navigation links and no user dropdown, since there
  is no logged-in user yet to show them for.
- What happens when a page's content is taller than the viewport and the user scrolls? The title
  bar stays visible at the top rather than scrolling out of view with the rest of the page.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The system MUST show a persistent title bar at the top of every page a user reaches
  after logging in, regardless of role.
- **FR-002**: The title bar MUST display "Appointment scheduler" as its title for System Admin and
  Patient users, and the user's clinic name as its title for Clinic Admin and Doctor users.
- **FR-003**: The title bar MUST show the logged-in user's name at its right end with a dropdown
  containing "Edit profile" and "Logout"; "Edit profile" does not need to perform any action in
  this feature.
- **FR-004**: Selecting "Logout" MUST end the user's session and return them to the login screen.
- **FR-005**: The title bar MUST show a row of navigation links positioned after the title, scoped
  to the logged-in user's role: System Admin sees "Register new clinic"; Clinic Admin sees
  "Doctors", "Patients", "Appointments"; Doctor sees "Patients", "Appointments"; Patient sees
  "Schedule appointment", "Appointments".
- **FR-006**: The first navigation link MUST always be "Home", and it MUST be visually distinguished
  from the other links whenever the user is on the Home page, so the user can tell where they are.
- **FR-007**: Hovering over any navigation link MUST visibly darken it, giving the user feedback
  that it is interactive.
- **FR-008**: For System Admin, selecting "Register new clinic" MUST take the user to the existing
  clinic-registration screen (Feature 001).
- **FR-009**: For System Admin, the Home page MUST show a "Registered Clinics" table listing every
  registered clinic's name, city, and state.
- **FR-010**: Clicking a clinic's row in the "Registered Clinics" table MUST expand that row in
  place to show the clinic's full detail together with its clinic admin's information, without
  navigating away from the Home page; clicking it again collapses it.
- **FR-011**: For Clinic Admin, selecting "Doctors" or "Patients" MUST take the user to that
  clinic's existing respective screen (Feature 001).
- **FR-012**: Selecting a navigation link whose destination page does not yet exist (Appointments,
  for Clinic Admin/Doctor/Patient; Schedule appointment, for Patient; Patients, for Doctor) MUST
  show the user a clear "not yet available" page rather than an error or a blank screen.
- **FR-013**: The Home page's content area (beyond the shared title bar) is not required to show
  upcoming-appointment information in this feature for Clinic Admin, Doctor, or Patient roles; that
  content is explicitly deferred until a dedicated Appointments feature exists.
- **FR-014**: The title bar MUST also appear on the login screen, before anyone is logged in,
  showing only "Appointment scheduler" as the title — with no navigation links and no user dropdown,
  since there is no logged-in user yet.
- **FR-015**: The title bar MUST use a strong, clearly visible background color (drawn from the
  shared theme) rather than blending into the page background, so it reads as a distinct, prominent
  bar on every screen.
- **FR-016**: The title bar MUST remain visible at the top of the viewport when a page's content is
  scrolled, rather than scrolling out of view with the rest of the page.

### Key Entities

- **Clinic** (existing entity, Feature 001): name, address (city, state, and the rest of its
  address), registered ID, and its first/associated clinic admin — the fields the "Registered
  Clinics" table and its row-expansion detail display.
- **Clinic Admin** (existing entity, Feature 001, a `User` with role `CLINIC_ADMIN`): name, email,
  and other profile fields — the information shown when a clinic's row is expanded.
- **Session/User** (existing concept, Feature 001): the logged-in user's name, role, and (for
  Clinic Admin/Doctor) associated clinic — drives the title bar's title text, nav links, and user
  menu.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: 100% of users see a role-appropriate title bar and navigation immediately on the page
  that follows a successful login, with no additional navigation required.
- **SC-002**: Every navigation link present for a role either takes the user to a working screen or
  clearly tells them the feature isn't available yet — none produce an error or a blank page.
- **SC-003**: A System Admin can view a specific clinic's full details, including its clinic admin's
  information, within 2 clicks of arriving at the Home page (open Home, click the row).
- **SC-004**: A user can log out from any page they're on within 2 clicks (open the name dropdown,
  click Logout), landing back at the login screen.
- **SC-005**: In a usability check, at least 90% of users can correctly identify which section of
  the app they're currently viewing from the navigation bar alone, without being told.

## Assumptions

- This feature reuses the existing authentication/session model and the four roles (System Admin,
  Clinic Admin, Doctor, Patient) established in Feature 001; no new roles are introduced.
- Per the resolved scope decision: "Register new clinic" (System Admin) and "Doctors"/"Patients"
  (Clinic Admin) link to the real, already-built Feature 001 screens. "Appointments" (Clinic
  Admin/Doctor/Patient), "Schedule appointment" (Patient), and "Patients" (Doctor — no
  Doctor-accessible page exists yet in Feature 001) lead to a minimal "not yet available" page for
  now, following the same minimal-now/polished-later pattern Feature 001 used for its login form
  ahead of the dedicated Login Page feature (APP-2).
- The "upcoming appointments" content the requester described for Clinic Admin, Doctor, and Patient
  home pages is explicitly out of scope for this feature and will be added once a dedicated
  Appointments feature exists, per the requester's own description.
- Because of the point above, this feature's home page content beyond the shared title bar/nav
  shell is substantive only for the System Admin role (the Registered Clinics table); the other
  three roles' home pages consist of the shared shell with minimal/placeholder body content until
  later features add real content.
- Row-expansion in the "Registered Clinics" table allows any number of rows to be expanded
  independently and simultaneously (standard expandable-table behavior), not one-at-a-time.
- The visual styling (colors, hover/active states, typography, spacing) of this new title bar and
  its content follows the shared Material theme established in Feature 002 rather than introducing
  a separate style.
