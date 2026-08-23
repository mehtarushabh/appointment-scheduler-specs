# Feature Specification: Paginate Appointments API

**Feature Branch**: `013-paginate-appointments-api`

**Created**: 2026-08-23

**Status**: Draft

**Input**: User description: "Paginate the appointments api. For, home page of clinic admin, doctor and patient. we currently only show today's appointments. For the clinic admin, this also took a lot of time to load. I think the filtering of removing all other appointments is happening at the front end. That's why we need to paginate the appointments api and also send a request body, where we can add a criteria. In the future, we will have adding a filter and search functionality for appointments. So, for the request of the appointments of the homepage, we can send a request body saying send only appointments before today's and today's. That way the api will return very few results and will be faster. In the actual appointments tab, we can show at most 50 records and then the next should be loaded when the user clicks on the next page. The table also over there must be able to handle the paginating, and the next api call must be made only after the user clicks on the next page."

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Dashboards load only the appointments they actually need (Priority: P1)

As a Clinic Admin, Doctor, or Patient, I want my home dashboard to only ask for the handful of
appointments it actually displays — instead of fetching my entire appointment history and
discarding most of it after the fact — so the dashboard loads quickly no matter how much
appointment history has built up over time.

**Why this priority**: This directly fixes the reported problem (the Clinic Admin dashboard "took
a lot of time to load" because filtering happens after everything is already downloaded) and is
the more urgent of the two asks, since it's actively slowing people down today.

**Independent Test**: Can be fully tested by giving a clinic/doctor/patient a large amount of
appointment history, opening their home dashboard, and confirming it still shows exactly what it
showed before (today's appointments, overdue appointments, or the patient's upcoming week) while
requesting only that relevant slice of data rather than the full history.

**Acceptance Scenarios**:

1. **Given** a Clinic Admin whose clinic has appointments spanning many months, **When** they open
   their home dashboard, **Then** it shows today's and overdue appointments exactly as before, and
   the request behind it asks only for appointments dated on or before today — not the clinic's
   entire appointment history.
2. **Given** a Doctor with the same situation, **When** they open their home dashboard, **Then**
   the same behavior applies to their own appointments.
3. **Given** a Patient, **When** they open their home dashboard, **Then** it continues to show
   their own upcoming week of appointments, requesting only that relevant slice of data rather
   than the patient's entire appointment history.
4. **Given** a dashboard has just loaded, **When** the user marks an overdue appointment Completed
   or Cancelled (existing capability), **Then** it disappears from the dashboard immediately, same
   as it does today.

---

### User Story 2 - The Appointments tab loads in manageable pages (Priority: P2)

As a Clinic Admin, Doctor, or Patient, I want the Appointments tab's tables to load a page of
appointments at a time instead of everything at once, and to fetch the next page only when I ask
for it, so the screen stays responsive regardless of how many appointments exist.

**Why this priority**: Builds on the same underlying capability as User Story 1 (a way to ask for
a specific, bounded slice of appointments) but addresses a screen people visit less often than
their home dashboard, so it's valuable but slightly less urgent.

**Independent Test**: Can be fully tested by giving a clinic/doctor/patient more than 50
appointments in a given state, opening the Appointments tab, confirming only the first 50 appear,
and confirming the next 50 load only after explicitly requesting the next page — not before, and
not all at once.

**Acceptance Scenarios**:

1. **Given** more than 50 appointments match a table's own criteria (Scheduled, or Cancelled/
   Completed), **When** the Appointments tab loads, **Then** only the first 50 appear, along with
   a clear way to tell there are more.
2. **Given** the first page is showing, **When** the user asks to see the next page, **Then** the
   next 50 (or fewer, if that's all that's left) appear, and only then is that data requested — it
   is never pre-loaded before the user asks for it.
3. **Given** the user has moved forward at least one page, **When** they ask to go back, **Then**
   they can return to an earlier page.
4. **Given** the last page is showing, **When** the user looks at the paging control, **Then**
   moving further forward is clearly unavailable.
5. **Given** 50 or fewer appointments match a table's criteria, **When** the Appointments tab
   loads, **Then** everything fits on one page and moving forward is unavailable from the start.

---

### Edge Cases

- What happens when a clinic/doctor/patient has zero appointments matching a dashboard's or table's
  criteria? The existing empty-state messaging for that screen is unchanged.
- What happens if the user tries to move to the next/previous page while the current page is still
  loading? The application's existing behavior of blocking further action until an in-progress
  request finishes applies here too, same as everywhere else today.
- What happens if someone else changes an appointment that's already visible on a page the user is
  looking at? The visible page does not update itself in real time; the user sees the change after
  their next action that re-requests data (e.g., moving to another page or reloading), consistent
  with how this application already behaves everywhere else.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The system MUST let a caller ask for appointments matching a specific set of
  criteria (such as a date boundary, or which state(s) an appointment is in) instead of always
  returning that person's or clinic's entire appointment history.
- **FR-002**: The Clinic Admin's and Doctor's home dashboards MUST request only SCHEDULED
  appointments dated on or before today — covering both the existing "Today's appointments" and
  "Overdue appointments" sections from that same, small request — instead of fetching every
  appointment and filtering afterward.
- **FR-003**: The Patient's home dashboard MUST continue to show only the upcoming week of
  appointments (today through 6 days ahead), now requested directly as that slice of data instead
  of being filtered out of the patient's entire appointment history after the fact. A Patient
  cannot act on an overdue appointment (no Complete/Cancel actions), so — unlike Clinic Admin/
  Doctor — their dashboard's criteria stays forward-looking rather than switching to an "on or
  before today" view.
- **FR-004**: The Appointments tab MUST load appointments in pages of at most 50 records at a
  time, independently for its Scheduled table and its Past-appointments (Cancelled/Completed)
  table.
- **FR-005**: The Appointments tab MUST NOT request a further page of either table until the user
  explicitly asks for it — no page beyond the one currently shown is ever pre-loaded in advance.
- **FR-006**: The Appointments tab MUST let the user move both forward and backward through the
  pages of a table they've already loaded, and MUST make clear when there is no further page to
  move to.
- **FR-007**: Marking an appointment Completed or Cancelled from a dashboard or from the
  Appointments tab MUST continue to update what's displayed immediately, without requiring a
  manual refresh — unchanged from today's behavior.
- **FR-008**: This criteria-and-paging mechanism MUST be designed so that a future requirement to
  filter or search appointments (e.g., by patient, doctor, or a custom date range) can be added
  without reworking this feature's foundation — this feature does not itself add any filter or
  search controls, only the underlying capability those will eventually build on.

### Key Entities

- **Appointment search criteria**: Describes which appointments a request is asking for — for
  example, a date boundary and/or which state(s) (Scheduled, Cancelled, Completed) to include.
  Not a stored record — it exists only for the duration of a single request, and is deliberately
  shaped so a future feature can add more criteria (e.g., a specific doctor or patient, a custom
  date range) without redesigning this one.
- **Page of appointments**: A bounded slice of matching appointments (at most 50 at a time for the
  Appointments tab) returned together with enough information to know whether more pages exist and
  to move between pages already visited.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: A Clinic Admin's home dashboard loads in under 2 seconds regardless of how many
  historical appointments their clinic has accumulated.
- **SC-002**: The amount of appointment data requested for any home dashboard no longer grows with
  a clinic's, doctor's, or patient's total appointment history — it stays proportional only to
  what that dashboard actually displays.
- **SC-003**: Opening the Appointments tab for a clinic/doctor/patient with hundreds of
  appointments feels no slower than opening it for one with only a handful.
- **SC-004**: 100% of "next page"/"previous page" actions on the Appointments tab complete without
  a full page reload.

## Assumptions

- Feature 012's "Overdue appointments" section and the existing "Today's appointments" section are
  both served from the one, same small request described in FR-002 — resolving (Completing/
  Cancelling) an appointment shown there continues to remove it from view immediately by updating
  the already-fetched, small result set in memory, exactly as it does today; nothing about that
  interaction changes.
- The Appointments tab's existing sort order (soonest date/time first) is preserved, just
  evaluated as part of each page's request instead of across an entire history fetched up front.
- The Appointments tab will show how many total matching appointments exist (e.g., "1-50 of 237"),
  matching the range-indicator style this application already uses on its other list screens (the
  Registered Clinics list), so the paging control can be built consistently with that convention.
- No authorization or visibility rule changes: a Clinic Admin still only ever sees their own
  clinic's appointments, a Doctor only their own, and a Patient only their own — this feature only
  changes how much of that same, already-permitted data is requested and when.
- This feature does not add any user-facing filter or search controls (FR-008) — those are called
  out by the request itself as future work; this feature only ensures the underlying request
  mechanism won't need to be redesigned when that work happens.
