# Feature Specification: Appointments Table Sorting

**Feature Branch**: `020-appointments-table-sorting`

**Created**: 2026-08-24

**Status**: Draft

**Input**: User description: "Make the table sortable. based on the column clicked, either ascending or descending. The tricky part, date and time are sorted in 1 go. we can group these 2 columns as 1 column called date and time. Or we can keep them as it is and make them sort in a group. What do you suggest?"

## Clarifications

### Session 2026-08-24

- Q: Should Date and Time become one merged column, or stay as two columns that share one combined sort? (The user asked directly for a recommendation as part of the initiating request, rather than leaving this as an open fork.) → A: Keep Date and Time as two separate columns, exactly as they appear today. Clicking either one sorts the table by the combined date-and-time value (date first, time breaking ties within the same day), and both headers reflect the same active sort direction whenever either is the active sort column. Merging them into a single "Date & Time" column was rejected: it would restructure a table that just shipped across three roles for no functional benefit over the grouped-sort approach, and it removes the ability to visually scan dates or times independently.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Reorder the appointments list by any column (Priority: P1) 🎯 MVP

As a Clinic Admin, Doctor, or Patient viewing Appointments, I want to click a column heading to
sort the list by that column, and click it again to reverse the order, so I can find what I'm
looking for (e.g., the earliest appointment, a specific patient alphabetically, everything for one
doctor) without scrolling through the list in whatever order it happens to load in.

**Why this priority**: This is the entire feature — without it, "sortable" has no meaning. It is a
single, self-contained capability that delivers its full value on its own.

**Independent Test**: Open Appointments as any role, click each visible column heading once and
confirm the list reorders ascending by that column; click the same heading again and confirm it
reverses to descending; click a different heading and confirm the list now sorts by that column
instead.

**Acceptance Scenarios**:

1. **Given** the Appointments list is showing its default order, **When** a user clicks a column
   heading, **Then** the list immediately reorders ascending by that column's value, with no
   separate action needed.
2. **Given** a column is already the active sort (ascending), **When** the user clicks that same
   heading again, **Then** the list reorders descending by the same column.
3. **Given** one column is the active sort, **When** the user clicks a different column's heading,
   **Then** that new column becomes the active sort (ascending), replacing the previous one — the
   list is never sorted by two unrelated columns at once.
4. **Given** the Date heading and the Time heading are two separate columns, **When** the user
   clicks either one, **Then** the list sorts by date first and, for rows sharing the same date, by
   time — and the other of the two headings shows the same active-sort indicator, since both
   represent one shared sort.
5. **Given** the active sort is by Date/Time descending, **When** the user clicks the Time heading
   (not Date), **Then** the sort reverses to ascending — clicking either heading toggles the one
   shared Date/Time sort, not two independent ones.
6. **Given** a sort is active, **When** the user looks at the column headings, **Then** exactly one
   heading (or, for Date/Time, both) visibly shows which column is active and in which direction,
   without needing to click first to find out.
7. **Given** a sort is active and the list spans more than one page, **When** the user pages
   forward, **Then** the order is preserved correctly across the full result set — the row that
   should come first overall is on the first page, not just the first row happens to be first
   within whatever page loaded.
8. **Given** a sort is active, **When** the user changes any existing filter (Status, date range,
   Doctor, Patient), **Then** the current sort selection is kept — changing a filter does not reset
   sorting back to the default.

---

### Edge Cases

- What happens when the filtered list has no matching appointments? Sorting has nothing to act
  on — the existing "no appointments match the current filters" message is shown, unchanged.
- What happens when two appointments share the exact same date and time (e.g., two different
  doctors both have a 9:00 AM appointment that day)? Their relative order between each other does
  not need to be user-meaningful, but it must be stable — the same pair of rows must not swap
  places between one page load and the next with nothing else having changed.
- What happens for a role whose table hides a column that exists for another role (e.g., a
  Patient's own view has no "Patient" column, since it's always themselves)? Only the columns
  actually shown to that role can be sorted by — there is nothing to click for a column that isn't
  there.
- What happens if a user sorts by a column, then changes a filter so the sorted-by column's values
  change entirely (e.g., sorting by Doctor, then narrowing the Doctor filter to a single doctor)?
  The sort stays active and simply has less to distinguish — every remaining row already matches
  the same doctor, so the list's order among them is unaffected in any confusing way.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The Appointments list MUST let a user sort it by clicking any of its column headings
  that has a value to sort by (Patient, Doctor, Date, Time, Status) — the Actions column (Cancel/
  Complete) is not sortable, since it has no data value.
- **FR-002**: Clicking a column heading that is not the current active sort MUST make it the active
  sort, ascending, immediately — no separate "Apply" action.
- **FR-003**: Clicking the column heading that is already the active sort MUST reverse it to
  descending; clicking it again MUST return it to ascending.
- **FR-004**: Only one sort is ever active at a time — clicking a different column's heading MUST
  replace the previous active sort with the new one (ascending), not add a second sort dimension.
- **FR-005**: The Date and Time columns MUST behave as one shared sort: clicking either one sorts
  the list by date, then by time for rows on the same date; both headings MUST show the same
  active-sort indicator (which column, which direction) whenever either is the active sort.
- **FR-006**: The system MUST visually indicate, on the column heading(s) themselves, which column
  is the current active sort and whether it is ascending or descending.
- **FR-007**: Sorting MUST reflect the entire current filtered result set, not only the rows on the
  currently visible page — the first row shown must genuinely be first (or last, if descending)
  among every matching appointment, not just first within one page's worth.
- **FR-008**: Changing the active sort MUST return the list to its first page.
- **FR-009**: Changing any existing filter (Status, From/To date, Doctor, Patient) MUST preserve
  the currently active sort rather than resetting it to the default.
- **FR-010**: Before a user has clicked any column heading, the list MUST show its existing default
  order (soonest date and time first) unchanged from today.
- **FR-011**: Sorting applies only to the Appointments page's list — no other table in the
  application is affected by this feature.
- **FR-012**: A role that does not see a particular column (e.g., a Patient's view has no Patient
  column) MUST NOT be offered a way to sort by that column.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: A user can reorder the Appointments list by any sortable column using only a single
  click on that column's heading, with the reordered list reflected immediately.
- **SC-002**: 100% of the time, sorting by Date or Time produces a chronologically correct order
  (earliest-to-latest or latest-to-earliest, date first and time breaking same-day ties), regardless
  of which of the two headings was clicked.
- **SC-003**: 100% of the time, the row a user expects to see first (or last) for the active sort is
  correct across the entire filtered result set, including when paging through more than one page
  of results — not just correct within a single page.
- **SC-004**: A user can identify the current sort column and direction by looking at the column
  headings alone, without needing to click anything first.

## Assumptions

- This feature applies to the Appointments page's list only. No other table in the application
  (Doctors, Patients, Registered Clinics, a Doctor's leave tables) is in scope — the user's own
  description of the "tricky part" (a combined Date-and-Time sort) is specific to columns that only
  exist on the Appointments list today.
- Sorting is a single active column (or the shared Date/Time pair) at a time — there is no
  secondary/tie-breaking sort a user can additionally choose beyond Date/Time's own built-in
  date-then-time behavior, and no way to select more than one sort column at once (e.g., no
  Shift-click-to-add-a-second-sort).
- There is no explicit "clear sort" control — a user returns to the default order by leaving the
  Appointments page and coming back, consistent with how this application does not persist other
  view state (filters, page position) across visits either.
- A newly-opened Appointments page always starts at the existing default order (soonest date and
  time first, per today's behavior) with no sort marked active, exactly as it does today before
  this feature exists.
- The visual indicator for the active sort column/direction reuses this application's existing
  design language (e.g., an arrow icon) rather than introducing a new one.
