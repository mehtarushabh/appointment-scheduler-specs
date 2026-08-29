# Feature Specification: Select All in Multi-Select Dropdowns

**Feature Branch**: `025-select-all-dropdowns`

**Created**: 2026-08-26

**Status**: Draft

**Input**: User description: "In the search page. Can you add "select all" option in the doctor/patient dropdowns. And all other dropdowns throughout the application."

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Selecting or clearing every option in one action (Priority: P1)

A Clinic Admin or Doctor filtering the Appointments page by Doctor and/or Patient wants to select
every doctor (or every patient) at once, instead of checking each one individually — and just as
easily clear the whole selection back to none. Today they can only toggle one checkbox at a time.

**Why this priority**: This is the entire feature. There's no smaller independently-valuable slice
to build first, and no second story — the same one control needs to work identically everywhere
this kind of dropdown appears, today and in the future.

**Independent Test**: Open the Appointments page as a Clinic Admin, open the Doctor filter, use
"select all" and confirm every doctor becomes checked and the appointment list filters
accordingly; use it again and confirm every doctor becomes unchecked. Repeat for the Patient
filter.

**Acceptance Scenarios**:

1. **Given** a Doctor (or Patient) filter dropdown with no options selected, **When** the user
   chooses "select all", **Then** every option currently in the list becomes selected.
2. **Given** a Doctor (or Patient) filter dropdown with every option selected, **When** the user
   chooses "select all" again, **Then** every option becomes deselected.
3. **Given** a Doctor (or Patient) filter dropdown with only some options selected, **When** the
   user chooses "select all", **Then** every option becomes selected (the partial state resolves
   to "all", not "none").
4. **Given** the user has typed into the dropdown's search box, narrowing which options are shown,
   **When** they choose "select all", **Then** only the currently-visible (search-matching)
   options are affected — any already-selected option that's temporarily hidden by the search
   stays selected, untouched.
5. **Given** a dropdown with no options to select at all, **When** the user opens it, **Then** no
   "select all" control is offered (nothing to select).

---

### Edge Cases

- What happens when the user selects all, then narrows the search, then selects all again on the
  smaller filtered set? Every option matching the current search becomes selected, in addition to
  whatever was already selected outside that search (Acceptance Scenario 4) — selections are never
  silently lost because of an unrelated search term.
- What happens when the user selects all, then manually unchecks one option? Only that one option
  is deselected; every other previously-selected option is unaffected.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: Every dropdown in the application that allows selecting more than one option at once
  MUST offer a single "select all" control that selects every option currently shown in that
  dropdown.
- **FR-002**: The same control MUST also clear the selection back to none when every currently
  shown option is already selected — one control serves both selecting and clearing.
- **FR-003**: When a dropdown's options are narrowed by an in-panel search, "select all" MUST
  apply only to the options currently matching that search, and MUST NOT change the selection
  state of any option the search is currently hiding.
- **FR-004**: A dropdown with no options available MUST NOT show a "select all" control.
- **FR-005**: This MUST apply to the Appointments page's Doctor and Patient filters today, and to
  any other dropdown in the application that allows selecting more than one option — both those
  that exist now and any added later.
- **FR-006**: A dropdown that only ever allows choosing exactly one option (e.g., Biological Sex,
  Status, State) is unaffected by this feature — "select all" has no meaning where only one
  selection is possible at a time.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: A user filtering by Doctor or Patient can select every option in one action instead
  of clicking each checkbox individually, regardless of how many options exist.
- **SC-002**: A user can clear a fully-selected dropdown back to empty in that same one action.
- **SC-003**: Every multi-select dropdown in the application behaves identically with respect to
  "select all" — a user who learns the control in one place already knows how it works everywhere
  else it appears.

## Assumptions

- **One shared control, one place it's built**: Today, exactly one reusable dropdown component in
  the application supports selecting more than one option — the Appointments page's Doctor and
  Patient filters both already use it (confirmed by reading the actual source, not assumed). "All
  other dropdowns throughout the application" is satisfied by adding this to that one shared
  component: every current use (Doctor, Patient) gets it immediately, and FR-005's "any added
  later" is satisfied structurally, because any future multi-select dropdown that reuses the same
  shared component inherits the same "select all" behavior automatically, with no separate work
  required per dropdown.
- **Single-select dropdowns are out of scope**: The application's other dropdowns (Biological Sex,
  Status, State/Country, relationship types, etc.) each allow choosing exactly one value — "select
  all" doesn't apply to them, and this feature does not change them (FR-006). The Appointments
  page's Status filter already has its own "All" option as a single selectable value, which
  already serves the equivalent purpose for a single-select field — no change needed there either.
- **Select-all scope is the visible (searched) set, not the whole list**: When a dropdown's
  built-in search narrows what's shown, "select all" acts only on what's currently visible, and
  never deselects an already-selected option merely because a search term is temporarily hiding
  it (FR-003, Acceptance Scenario 4) — the more predictable, less-destructive of the two reasonable
  behaviors, and the one used as the default here since selections silently disappearing due to an
  unrelated search would be surprising and hard to notice.
- **One toggle, not two separate actions**: "Select all" and "clear all" are the same control
  (FR-002), following the standard select-all-checkbox convention (checked/unchecked/indeterminate)
  rather than two separate buttons — simpler for both the person using it and whoever builds it.
