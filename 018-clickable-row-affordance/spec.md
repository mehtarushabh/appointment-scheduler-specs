# Feature Specification: Clickable Row Hover Affordance & Leave Button Placement

**Feature Branch**: `018-clickable-row-affordance`

**Created**: 2026-08-24

**Status**: Draft

**Input**: User description: "For the doctor's leave screen, move the add leave button to the right of the screen. same line as \"My schedule\". 2nd in the patient's table, as the row is clickable. show a hand when you hover on the row. Same thing for other tables also which are clickable. Also add this to the constitution to add the hand on any row which is clickable" (accompanied by two screenshots: the Doctor's "My schedule" screen, showing the "Add leave" button on its own line below the heading rather than beside it; and the Clinic Admin's "Patients" table, whose rows have no visual indication that clicking one does anything.)

## User Scenarios & Testing *(mandatory)*

### User Story 1 - A clickable table row visibly invites clicking (Priority: P1)

As any user looking at a table whose rows are interactive (clicking one reveals more detail), I want to see a hand/pointer cursor when I hover over a row, so I can tell before I click that the row responds to clicking, the same way I already can for buttons and links elsewhere in the app.

**Why this priority**: This is a small, one-line fix repeated across every screen with an interactive table, but it addresses a real, systemic gap — none of today's interactive tables give any visual sign a row is clickable, so this delivers the most user-facing value and is the reason the requester also wants it captured as a lasting rule (see the Assumptions section).

**Independent Test**: On each of the app's currently-interactive tables (Clinic Admin's Patients list, a Doctor's Patients list, Clinic Admin's Doctors list, System Admin's Registered Clinics list), hover over any data row and confirm the cursor changes to a pointer/hand; hover over a row in a table that is *not* interactive (e.g., the Appointments list, or a Doctor's leave tables) and confirm the cursor does not change.

**Acceptance Scenarios**:

1. **Given** a Clinic Admin viewing the Patients list, **When** they hover over any patient's row, **Then** the cursor changes to a pointer/hand for as long as the pointer is over that row.
2. **Given** a Doctor viewing their Patients list, **When** they hover over any patient's row, **Then** the cursor changes to a pointer/hand, the same as Scenario 1.
3. **Given** a Clinic Admin viewing the Doctors list, **When** they hover over any doctor's row, **Then** the cursor changes to a pointer/hand.
4. **Given** a System Admin viewing the Registered Clinics list on their home screen, **When** they hover over any clinic's row, **Then** the cursor changes to a pointer/hand.
5. **Given** a user viewing a table whose rows are not clickable (e.g., the Appointments list, or a Doctor's upcoming/past leave tables), **When** they hover over a row, **Then** the cursor does not change — it stays the ordinary default cursor, since nothing happens if that row is clicked.
6. **Given** any of the tables in Scenarios 1-4, **When** a row is clicked, **Then** it behaves exactly as it does today (expanding to show further detail) — this feature changes only the hover appearance, not what clicking does.

---

### User Story 2 - The "Add leave" action sits beside the "My schedule" heading (Priority: P2)

As a Doctor viewing my schedule, I want the "Add leave" button positioned beside the "My schedule" heading rather than on its own line below it, so the page's primary action is immediately visible in the page's title area, consistent with how other screens in the app place their main action next to their heading.

**Why this priority**: This is a single, independent, cosmetic layout correction — valuable on its own, but smaller in scope than User Story 1, and it doesn't depend on it.

**Independent Test**: Log in as a Doctor, open "My schedule," and confirm the "Add leave" button appears on the same horizontal line as the "My schedule" heading, at the right side of that line.

**Acceptance Scenarios**:

1. **Given** a Doctor opens "My schedule," **When** the page loads, **Then** the "Add leave" button appears on the same line as the "My schedule" heading, aligned to the right side of the page, instead of on its own line beneath the heading.
2. **Given** the repositioned button, **When** the Doctor clicks it, **Then** it opens the same "add leave" action it already does today — this feature changes only where the button sits, not what it does.

---

### Edge Cases

- What happens to a table whose rows are clickable but whose cells also contain their own clickable controls (e.g., a button or link inside a cell)? The row-level hover cursor applies to the row as a whole; an interactive control inside a cell keeps its own normal cursor behavior, unaffected by this feature.
- What happens to the Clinic Settings screen's working-hours table? Its rows are not clickable — each row is a set of editable form fields laid out as a table, not a row a user clicks to reveal more — so it is unaffected by this feature and keeps its default cursor, consistent with User Story 1 Scenario 5's rule.
- What happens if a future screen adds a new table with clickable rows? It's expected to follow the same rule this feature establishes (see Assumptions) rather than needing its own one-off fix later.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: When a user hovers over a row in the Patients list (Clinic Admin view), the system MUST show a pointer/hand cursor for as long as the pointer remains over that row.
- **FR-002**: When a user hovers over a row in a Doctor's own Patients list, the system MUST show a pointer/hand cursor, matching FR-001.
- **FR-003**: When a user hovers over a row in the Doctors list (Clinic Admin view), the system MUST show a pointer/hand cursor, matching FR-001.
- **FR-004**: When a user hovers over a row in the Registered Clinics list (System Admin home screen), the system MUST show a pointer/hand cursor, matching FR-001.
- **FR-005**: The system MUST NOT change the cursor for rows in a table whose rows are not clickable (including, today, the Appointments list and a Doctor's upcoming/past leave tables) — only a row that already responds to a click gains the pointer/hand cursor.
- **FR-006**: This feature MUST NOT change what happens when any row identified in FR-001 through FR-004 is clicked — only the hover-state cursor changes; existing row-click behavior (expanding to show further detail) is preserved exactly as it is today.
- **FR-007**: On the Doctor's "My schedule" screen, the system MUST position the "Add leave" button on the same line as the "My schedule" heading, at the right side of that line, rather than on a separate line below the heading.
- **FR-008**: This feature MUST NOT change what the "Add leave" button does when clicked — only its position on the page.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: 100% of the app's currently-interactive tables (Patients [Clinic Admin], Patients [Doctor], Doctors, Registered Clinics) show a pointer/hand cursor when any data row is hovered.
- **SC-002**: 100% of the app's non-interactive tables (Appointments, a Doctor's leave tables) show no cursor change on hover, confirming the affordance is applied only where it's accurate.
- **SC-003**: In a visual check of the Doctor's "My schedule" screen, the "Add leave" button and the "My schedule" heading are judged to be on the same line by 100% of reviewers, with the button on the right.
- **SC-004**: Zero functional regressions: every row-click and button-click action covered by this feature (profile/detail expansion, "Add leave") behaves identically to before this feature, confirmed by the app's existing automated tests for those screens continuing to pass unmodified.

## Assumptions

- "Clickable row" means a table row that already has its own click behavior today (expanding inline to reveal more detail, in every case identified for this feature) — not a row that merely contains a clickable button or link within one of its cells. A table whose rows contain interactive controls but have no row-level click handler of their own (e.g., the Appointments list's Cancel/Complete buttons) is not in scope; those buttons already show the ordinary pointer cursor a clickable button always has.
- The four tables named in FR-001 through FR-004 (Patients [Clinic Admin], Patients [Doctor], Doctors, Registered Clinics) are the complete current set of clickable-row tables in the app, confirmed by inspecting every table in the codebase; the Appointments list, a Doctor's leave tables, and the Clinic Settings working-hours table are confirmed non-clickable-row and are explicitly out of scope.
- The requester's closing instruction — to also add this as a standing rule in the project's governance documentation so future clickable tables follow the same convention from the start — is a project-governance action, handled separately from this feature's own implementation (which only fixes today's four tables and the one button). It is not itself a functional requirement of this feature, since a specification describes product behavior, not the project's internal governance process.
- This feature is scoped to the hover cursor only, not a broader hover effect (e.g., a background-color highlight on the hovered row) — the requester asked specifically for "a hand," not a more elaborate hover treatment, and this spec does not expand that scope.
- "Same line as My schedule" means the button sits in the page's title/header area beside the heading text, consistent with how other list screens in the app already place their primary action next to their own heading — not that it shares the exact same HTML heading element as the text.
