# Feature Specification: Appointment Filters

**Feature Branch**: `019-appointment-filters`

**Created**: 2026-08-24

**Status**: Draft

**Input**: User description: "Appointment Filters. Only available on appointments page. Must trigger on choose, no need to click search or filter. User must be able to filter appointments. Filter criteria: Status (as a dropdown). From date (date picker, default: today's date). To date (date picker, default: 2 months from today). Doctor name (dropdown with checkbox, can select multiple. relevant for clinic admin and patient. Should also be able to type to search). Patient name (dropdown with checkbox, can select multiple. relevant for doctor and clinic admin. Should also be able to type to search). status (dropdown, default value "ALL". total 4 options including "ALL")."

## Clarifications

### Session 2026-08-24

- Q: Today's Appointments page shows two separate tables — "Scheduled" and "Past appointments" (cancelled/completed) — each independently paginated. The new Status filter (All/Scheduled/Cancelled/Completed) doesn't map cleanly onto that existing split. How should they fit together? → A: Replace both tables with a single, unified, filterable list. Status becomes just another filter — picking a specific status narrows to it, and "All" shows every status together. The separate "Past appointments" table goes away; the Status filter (including "All") is how a user now reaches what the two tables used to show separately.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Narrow the appointments list without an extra step (Priority: P1)

As a Clinic Admin, Doctor, or Patient viewing Appointments, I want to filter the list by status,
date range, and (where it applies to my role) doctor or patient, with the list updating the moment
I make each choice, so I can find the appointments I'm looking for without hunting through
everything or clicking an extra button to see the result.

**Why this priority**: This is the entire feature — a single, immediate-feedback way to narrow a
list that today shows every scheduled and every past appointment split across two separate,
unfiltered tables.

**Independent Test**: Open Appointments as any role, change the Status filter, then the date
range, and confirm the list updates immediately after each change with no separate action needed;
as a Clinic Admin, additionally select one or more doctors and confirm the list narrows further.

**Acceptance Scenarios**:

1. **Given** a user opens Appointments, **When** the page loads, **Then** they see one list of
   appointments (not two separate tables) matching the default filters: Status "All", from today's
   date through two months from today.
2. **Given** a user changes the Status filter to a specific value, **When** they make that
   selection, **Then** the list immediately shows only appointments in that status — no button
   click needed.
3. **Given** a user changes the From date or the To date, **When** they pick a new date, **Then**
   the list immediately reflects the new date range.
4. **Given** a Clinic Admin or a Patient uses the Doctor filter, **When** they check one or more
   doctors' names, **Then** the list immediately narrows to appointments with any of the selected
   doctors.
5. **Given** a Doctor or a Clinic Admin uses the Patient filter, **When** they check one or more
   patients' names, **Then** the list immediately narrows to appointments with any of the selected
   patients.
6. **Given** a user has one or more filters set, **When** they clear a filter (e.g., set Status
   back to "All," or uncheck every selected doctor), **Then** the list immediately widens back out
   accordingly.
7. **Given** multiple filters are set at once (e.g., a status, a date range, and one or more
   doctors), **When** the list updates, **Then** it reflects all of those filters together, not
   just the most recently changed one.
8. **Given** the filtered results span more than one page, **When** the user pages through them,
   **Then** the pagination reflects the current filters, not the full unfiltered set.

---

### User Story 2 - Each role sees only the filters that make sense for them (Priority: P2)

As a Doctor, I don't want to see a filter for picking which doctor's appointments to show, since
every appointment on this page is already mine; as a Patient, I don't want a filter for picking
which patient's appointments to show, for the same reason.

**Why this priority**: A smaller, independent refinement of User Story 1 — the filtering
capability itself is the primary value; which exact filters appear per role is a secondary
precision detail that doesn't block the rest of the feature from working.

**Independent Test**: Open Appointments as a Doctor and confirm no Doctor filter is present; open
it as a Patient and confirm no Patient filter is present; open it as a Clinic Admin and confirm
both are present.

**Acceptance Scenarios**:

1. **Given** a Clinic Admin or a Patient views Appointments, **When** the filters are shown,
   **Then** a Doctor filter is among them.
2. **Given** a Doctor views Appointments, **When** the filters are shown, **Then** no Doctor filter
   is present.
3. **Given** a Doctor or a Clinic Admin views Appointments, **When** the filters are shown,
   **Then** a Patient filter is among them.
4. **Given** a Patient views Appointments, **When** the filters are shown, **Then** no Patient
   filter is present.

---

### Edge Cases

- What happens if a user picks a From date that is after the current To date (or a To date before
  the current From date)? The system keeps the range valid — either by adjusting the other date to
  match or by not allowing the selection that would create an invalid range — rather than silently
  showing zero or nonsensical results.
- What happens to the Cancel/Complete actions that appear on a Scheduled appointment today? They
  continue to appear exactly as they do today — only on a row whose status is Scheduled, and only
  for a Clinic Admin or Doctor — now within the single unified list instead of a table that was
  implicitly all-Scheduled.
- What happens if no doctors (or no patients) are checked in a multi-select filter? That dimension
  simply isn't used to narrow the list — an empty selection means "don't restrict by this," not
  "show nothing."
- What happens when a Doctor or Patient filter's dropdown has nothing to show (e.g., a brand-new
  Doctor with no appointments yet, so there are no patients to offer as filter options)? The
  dropdown shows a clear "nothing to select yet" state rather than an error.
- What happens to a user's filter choices if they navigate away from Appointments and come back?
  They reset to the defaults — Status "All," today through two months from today, no doctors or
  patients selected.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The Appointments page MUST offer one set of filter controls (Status, From date, To
  date, and — where applicable to the viewer's role — Doctor and Patient) governing a single list
  of appointments, replacing today's two separate, unfiltered "Scheduled" and "Past appointments"
  tables.
- **FR-002**: Selecting or changing any filter's value MUST update the appointments shown
  immediately — no separate "Search" or "Apply filters" action exists or is required.
- **FR-003**: The Status filter MUST be a single-choice control offering exactly four options:
  "All" (the default), "Scheduled," "Cancelled," and "Completed."
- **FR-004**: The From date filter MUST default to today's date, and the To date filter MUST
  default to two months after today; both MUST be changeable to any date via a date-picker control.
- **FR-005**: The system MUST show only appointments whose date falls on or after the selected From
  date and on or before the selected To date.
- **FR-006**: The system MUST keep the From/To date range valid at all times — it MUST NOT allow a
  combination where the From date is later than the To date.
- **FR-007**: For a Clinic Admin or a Patient, the system MUST offer a Doctor filter that allows
  selecting more than one doctor at once via checkboxes, with the ability to narrow the offered
  doctor names by typing.
- **FR-008**: For a Doctor, the system MUST NOT present a Doctor filter, since their own
  appointments are already limited to themselves.
- **FR-009**: For a Doctor or a Clinic Admin, the system MUST offer a Patient filter that allows
  selecting more than one patient at once via checkboxes, with the ability to narrow the offered
  patient names by typing.
- **FR-010**: For a Patient, the system MUST NOT present a Patient filter, since their own
  appointments are already limited to themselves.
- **FR-011**: When one or more doctors are selected in the Doctor filter, the system MUST show only
  appointments with any of the selected doctors; when none are selected, the Doctor filter MUST NOT
  narrow the results at all.
- **FR-012**: When one or more patients are selected in the Patient filter, the system MUST show
  only appointments with any of the selected patients; when none are selected, the Patient filter
  MUST NOT narrow the results at all.
- **FR-013**: The system MUST apply every currently-set filter together — Status, the date range,
  and any selected doctors/patients all narrow the same list at once, not independently of one
  another.
- **FR-014**: This feature MUST preserve the existing Cancel/Complete actions exactly as they work
  today: available only on an appointment whose status is Scheduled, and only for a Clinic Admin or
  Doctor.
- **FR-015**: Changing any filter MUST return the filtered results starting from the first page of
  results.
- **FR-016**: This feature's filter controls MUST be available only on the Appointments page — no
  other screen in the application is affected by this feature.
- **FR-017**: Filtering MUST NOT change which appointments a user is permitted to see at all (a
  Clinic Admin's own clinic, a Doctor's own appointments, a Patient's own appointments) — it only
  narrows the results within whatever set that user could already see.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: A user can narrow the Appointments list by status, date range, and (where
  applicable) one or more doctors or patients using only selections — zero button clicks beyond the
  selections themselves.
- **SC-002**: 100% of filter changes are reflected in the displayed appointments as part of the
  same interaction that made the change, with no separate confirmation step.
- **SC-003**: In 100% of sessions, a Doctor never sees a Doctor filter and a Patient never sees a
  Patient filter, while a Clinic Admin sees both.
- **SC-004**: 100% of Cancel/Complete actions available before this feature remain available,
  under the same conditions, after it.
- **SC-005**: On first opening Appointments, a user sees the appointments matching the default
  filters (Status "All," today through two months out) without performing any filtering action.

## Assumptions

- Per the resolved clarification above, this feature replaces today's two separate "Scheduled" and
  "Past appointments" tables with one unified, filterable list — the Status filter (including its
  "All" option) is how a user now reaches what the two tables used to show separately.
- An unchecked/empty Doctor or Patient filter means "no restriction on that dimension," not "show
  nothing" — the standard convention for a multi-select filter.
- Typing into the Doctor or Patient filter narrows which names are offered as checkbox options
  within that dropdown; it does not, by itself, filter the appointments list until a name is
  actually checked.
- The names offered by the Doctor filter (for a Clinic Admin or Patient) and by the Patient filter
  (for a Doctor or Clinic Admin) are limited to people the viewer could actually have a matching
  appointment with — a Clinic Admin's own clinic's doctors/patients, and specifically the doctors
  or patients a Patient/Doctor has an appointment history with — rather than every person in the
  system, so the filter never offers a choice that could only ever return zero results.
- Filter selections apply only for the current visit to the Appointments page; they reset to the
  defaults the next time the page is opened, consistent with no other screen in this application
  persisting user-chosen view state today.
- Which appointments a user is allowed to see at all is unchanged by this feature — filtering
  narrows within the existing, already-governed visible set (a Clinic Admin's own clinic, a
  Doctor's own appointments, a Patient's own appointments); it does not expand what any role can
  see.
