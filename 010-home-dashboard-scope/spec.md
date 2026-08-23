# Feature Specification: Home Dashboard Scoping & Appointments Tab Split

**Feature Branch**: `010-home-dashboard-scope`

**Created**: 2026-08-22

**Status**: Draft

**Input**: User description: "clinic admin homepage. change title to \"Today's appointments\". We will only show appointments scheduled during that day on the dashboard. Clinic admin can go to the appointments tab to see all future and past appointments as well. We need to create 2 tables in the appointments tab. One table for the appointments which are in scheduled state. Other table below that with the title \"Past appointments\" in which all appointments with cancelled and completed status will be there. Similar concept will be there for doctor's homepage as well. Only show today's appointments. The doctor must go to the appointments tab to see all other appointments. For the patient homepage, we will show 1 upcoming week's appointments on the homepage, instead of 1 day. This value will be customizable in the future spec, when we do the user profile edit."

## User Scenarios & Testing *(mandatory)*

<!--
  IMPORTANT: User stories should be PRIORITIZED as user journeys ordered by importance.
  Each user story/journey must be INDEPENDENTLY TESTABLE - meaning if you implement just ONE of them,
  you should still have a viable MVP (Minimum Viable Product) that delivers value.
-->

### User Story 1 - Clinic Admin sees only today's clinic-wide activity on the home dashboard (Priority: P1)

As a Clinic Admin, when I open my home dashboard, I want to see only the appointments scheduled to happen across my clinic today, under a clear "Today's appointments" heading, so the dashboard answers "what's happening today" at a glance instead of mixing in unrelated future or past appointments.

**Why this priority**: The Clinic Admin home dashboard is the first screen seen after login and the most frequently visited; narrowing it to a genuinely daily view is the highest-value, most visible change in this feature.

**Independent Test**: Can be fully tested by logging in as a Clinic Admin with a mix of appointments scheduled today, in the future, and in the past (some cancelled/completed), and confirming only today's still-scheduled appointments appear on the home dashboard under the "Today's appointments" title.

**Acceptance Scenarios**:

1. **Given** a Clinic Admin's clinic has appointments scheduled for today, tomorrow, and last week, **When** they open the home dashboard, **Then** the page title reads "Today's appointments" and only today's scheduled appointments are listed.
2. **Given** a Clinic Admin's clinic has no appointments scheduled for today (regardless of past or future activity), **When** they open the home dashboard, **Then** a clear empty-state message is shown instead of an empty or misleading list.
3. **Given** a Clinic Admin wants to see appointments outside of today (past or future), **When** they navigate to the Appointments tab, **Then** they can see the clinic's full appointment history and upcoming schedule there.

---

### User Story 2 - Clinic Admin/Doctor's Appointments tab separates what's scheduled from what's over (Priority: P2)

As a Clinic Admin or Doctor, when I open the Appointments tab, I want to see a table of currently scheduled appointments and, below it, a clearly labeled "Past appointments" table of everything cancelled or completed, so I can tell at a glance what still needs attention versus what's already resolved.

**Why this priority**: This is the natural companion to User Story 1 — once the home dashboard is narrowed to "today," the Appointments tab becomes the only place to see everything else, so it needs to present that fuller picture clearly; it depends on the existing shared Appointments screen and doesn't require User Story 1 to be deployed first, but delivers the most value alongside it.

**Independent Test**: Can be fully tested by opening the Appointments tab as a Clinic Admin or Doctor with a mix of scheduled, cancelled, and completed appointments, and confirming scheduled ones appear in the first table while cancelled/completed ones appear together in a second table titled "Past appointments" below it.

**Acceptance Scenarios**:

1. **Given** a Clinic Admin or Doctor has both scheduled and resolved (cancelled/completed) appointments, **When** they open the Appointments tab, **Then** a first table lists only the scheduled ones and a second table, titled "Past appointments," lists only the cancelled/completed ones underneath it.
2. **Given** a scheduled appointment is cancelled or marked completed from the scheduled table, **When** the action succeeds, **Then** it moves out of the scheduled table and appears in the "Past appointments" table without needing a page reload.
3. **Given** there are no scheduled appointments, or no past appointments, **When** the Appointments tab is opened, **Then** each empty table shows its own clear empty-state message rather than an empty grid or a missing section.

---

### User Story 3 - Doctor sees only today's own appointments on the home dashboard (Priority: P3)

As a Doctor, when I open my home dashboard, I want to see only my own appointments scheduled for today, so I know what my day looks like without needing to open the Appointments tab.

**Why this priority**: Mirrors User Story 1 for a different role; equally valuable to the Doctor role but scoped separately since it's a distinct screen and audience, and can be delivered independently of the Clinic Admin change.

**Independent Test**: Can be fully tested by logging in as a Doctor with appointments scheduled today, in the future, and in the past, and confirming only today's still-scheduled ones appear on the Doctor's home dashboard, with everything else requiring a visit to the Appointments tab.

**Acceptance Scenarios**:

1. **Given** a Doctor has appointments scheduled for today and on other days, **When** they open the home dashboard, **Then** only today's scheduled appointments are listed there.
2. **Given** a Doctor wants to see their appointments outside of today, **When** they navigate to the Appointments tab, **Then** they can see their full schedule there, split into scheduled and past tables per User Story 2.

---

### User Story 4 - Patient sees the upcoming week's appointments on the home dashboard (Priority: P4)

As a Patient, when I open my home dashboard, I want to see my appointments scheduled within the next 7 days (instead of just a handful of the soonest ones), so the dashboard reflects a meaningful, consistent time window rather than an arbitrary count.

**Why this priority**: Extends the same "home dashboard shows a bounded, time-scoped preview" concept to the Patient role; lower priority than the Clinic Admin/Doctor changes since it's a widening of an already-reasonable existing preview rather than a new "today-only" restriction, and doesn't block or depend on the other stories.

**Independent Test**: Can be fully tested by logging in as a Patient with appointments scheduled at various points over the next month, and confirming only those falling within the next 7 days (today through 6 days from now) appear on the home dashboard, however many that is.

**Acceptance Scenarios**:

1. **Given** a Patient has scheduled appointments both within the next 7 days and further out, **When** they open the home dashboard, **Then** only the appointments within the next 7 days are listed there, regardless of how many that is.
2. **Given** a Patient has no appointments scheduled within the next 7 days, **When** they open the home dashboard, **Then** a clear empty-state message is shown.

---

### Edge Cases

- What happens when a Clinic Admin/Doctor's "today" spans a shift change or the app is used near midnight? "Today" is determined by the viewer's local calendar date at the moment the dashboard loads, consistent with how "today" is already determined elsewhere in the app (e.g., the scheduling calendar).
- What happens if an appointment's date changes (e.g., rescheduling) while a dashboard is open? The dashboard reflects whatever the server returns on load; it does not need to live-update if the underlying date changes from another screen or session.
- What happens on the Appointments tab when a Clinic Admin/Doctor has a very large number of scheduled or past appointments? Both tables show their full result set as returned by the server today (no new pagination is introduced by this feature); this matches the Appointments tab's existing behavior.
- What happens for a Patient exactly at the 7-day boundary? An appointment exactly 7 days from today (today + 6 full days later, i.e., the 7th day inclusive of today) is included; anything from the 8th day onward is not shown on the home dashboard.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The Clinic Admin home dashboard MUST display its heading as "Today's appointments" instead of "Welcome back."
- **FR-002**: The Clinic Admin home dashboard MUST show only appointments, across the whole clinic, that are scheduled for the current calendar day and are still in the scheduled state — no past, future, cancelled, or completed appointments are shown there.
- **FR-003**: The Doctor home dashboard MUST show only the Doctor's own appointments that are scheduled for the current calendar day and are still in the scheduled state, following the same "Today's appointments" concept as the Clinic Admin dashboard (title change applies identically).
- **FR-004**: The Appointments tab (available to Clinic Admin and Doctor) MUST present two separate tables: a first table listing every appointment currently in the scheduled state, and a second table, titled "Past appointments," listing every appointment in the cancelled or completed state.
- **FR-005**: The existing Cancel/Complete row actions on a scheduled appointment MUST remain available from the first (scheduled) table; the "Past appointments" table MUST NOT offer any row actions, since nothing there can still be managed.
- **FR-006**: When a scheduled appointment is cancelled or marked completed from the Appointments tab, it MUST move from the scheduled table to the "Past appointments" table without requiring the page to be reloaded.
- **FR-007**: The Patient home dashboard MUST show appointments scheduled within the upcoming 7 days (today through 6 days from now, inclusive), replacing the previous "soonest handful" preview — however many appointments fall in that window, all of them are shown.
- **FR-008**: The 7-day window used for the Patient home dashboard MUST be implemented as a single, named, easily adjustable value (not scattered/duplicated logic), so a future feature can make it a per-user configurable preference without needing to re-derive the underlying filtering logic.
- **FR-009**: Each of the home dashboards (Clinic Admin, Doctor, Patient) and each table on the Appointments tab MUST show a clear, distinct empty-state message when it has nothing to display, rather than an empty or missing section.
- **FR-010**: The Appointments tab's scheduled/past table split MUST apply the same way regardless of which role (Clinic Admin, Doctor, or Patient) is viewing it — a Patient's own Appointments tab is also split into a scheduled table and a "Past appointments" table, consistent with Clinic Admin and Doctor.

### Key Entities

*(Not applicable — this feature changes how existing appointment data is filtered, grouped, and labeled for display; it introduces no new data entities.)*

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: 100% of appointments shown on the Clinic Admin and Doctor home dashboards fall on the current calendar day and are in the scheduled state, verified by a review against each role's full appointment data.
- **SC-002**: 100% of appointments shown on the Patient home dashboard fall within the next 7 days (inclusive of today) and are in the scheduled state.
- **SC-003**: On the Appointments tab, 100% of scheduled-state appointments appear in the first table and 100% of cancelled/completed appointments appear in the "Past appointments" table, with zero appointments appearing in both or in neither.
- **SC-004**: In a review of each home dashboard and the Appointments tab across all three roles, reviewers agree each screen's title and content match what it claims to show (e.g., "Today's appointments" genuinely contains only today's activity).

## Assumptions

- "Today" is determined using the same local-calendar-day convention already used elsewhere in the application (e.g., the scheduling calendar's own "today" boundary), not a server-side or UTC-based definition.
- "Appointments scheduled during that day" (Clinic Admin/Doctor home dashboards) means appointments dated today and still in the scheduled state — a cancelled or completed appointment dated today is not shown on the home dashboard, since it isn't part of "what's happening today" going forward; it is still visible via the Appointments tab's "Past appointments" table.
- The existing arbitrary "soonest N appointments" preview cap used by the Clinic Admin/Doctor home dashboards prior to this feature is removed, since the dashboard's bounding mechanism changes from "a fixed count of upcoming appointments" to "everything scheduled today" — a single day's worth of clinic- or doctor-level activity is assumed to be a reasonably small, displayable set without needing an additional cap.
- The Patient home dashboard's 7-day window does not introduce an additional count-based cap either, for the same reason — a week's worth of a single patient's own appointments is assumed to be a small, displayable set.
- The Appointments tab's scheduled/past split applies uniformly to every role that can view it, including a Patient viewing their own appointments (confirmed with the requester during specification), so the same two-table layout and "Past appointments" title are used everywhere this screen appears.
- This feature only changes how existing appointment data is filtered, grouped, and labeled for display — it introduces no new fields, endpoints, or permissions, and does not change who can view or manage which appointments (existing FR-025/FR-027-style restrictions from prior features are unaffected).
- Making the Patient dashboard's 7-day window user-configurable is out of scope for this feature; it is only structured so that a future feature (introduced alongside user profile editing) can turn the current fixed 7-day default into a per-user preference without reworking the underlying filtering approach.
