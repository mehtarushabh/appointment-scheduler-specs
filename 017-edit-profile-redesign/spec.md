# Feature Specification: Edit Profile Page Redesign

**Feature Branch**: `017-edit-profile-redesign`

**Created**: 2026-08-23

**Status**: Draft

**Input**: User description: "Redesign of Edit profile page. Keep it something like this. This is just a sample page, we will follow our design language. The sections which are complete will have a green tick next to it. The selected secition will be displayed on the right. The fields under \"Edit profile\" like \"first name\" will be called \"Basic Information\"." (accompanied by a reference mockup image: a two-pane layout — a left-hand list of named sections, each with a green checkmark when complete, and the currently-selected section's fields shown in a panel on the right, with a Save action at the bottom of that panel.)

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Patient navigates a sectioned profile and sees completion at a glance (Priority: P1)

As a Patient with an in-progress profile, I want to see all of my profile's sections listed in one
place with a clear indicator of which ones I've already finished, and to work on one section at a
time without the others cluttering the screen, so I always know what's left and can focus on it
without scrolling past everything else.

**Why this priority**: This is the entire visible value of the redesign — replacing today's single
long page (Section 1's fields followed by an always-expanded accordion of Sections 2-5) with a
section list plus a focused detail view. Every other requirement in this feature exists to support
this.

**Independent Test**: Log in as a Patient with a mix of complete and incomplete sections, open Edit
Profile, and confirm the section list shows a checkmark next to only the complete ones, that
clicking each section replaces the detail view with that section's own fields, and that the list's
checkmarks update immediately after a section is saved and becomes complete.

**Acceptance Scenarios**:

1. **Given** a Patient opens Edit Profile, **When** the page loads, **Then** they see a list of
   their profile's sections (Basic Information, Emergency Contact, Insurance & Financial
   Responsibility, Clinical History & Health Intake, Legal Consents & Policy Acknowledgments) on one
   side, and one section's fields shown in a detail area, with a section selected by default so the
   detail area is never empty.
2. **Given** the section list is showing, **When** a Patient selects a different section, **Then**
   the detail area now shows only that section's fields, and the section previously shown is no
   longer displayed.
3. **Given** a section's required fields are all filled in (or, where applicable, explicitly marked
   not-applicable/none), **When** the Patient views the section list, **Then** that section shows a
   green checkmark; a section that is not yet complete shows no checkmark.
4. **Given** a Patient completes and saves a section that was previously incomplete, **When** the
   save succeeds, **Then** the section list's checkmark for that section appears immediately,
   without needing to reload the page.
5. **Given** a Patient has unsaved changes in the currently-selected section, **When** they select a
   different section without saving first, **Then** the unsaved changes are not persisted — the
   same behavior as navigating away from an unsaved form elsewhere in this application.

---

### User Story 2 - Every role sees their core fields under a clear "Basic Information" label (Priority: P2)

As any logged-in user, I want the personal-details fields I already edit today (name, date of
birth, address, and my role's own extra fields) to be clearly labeled as "Basic Information," so
it's obvious what this group of fields represents, consistent with how the newer profile sections
are already named.

**Why this priority**: This is a smaller, purely-labeling change that applies to every role, not
just Patient, and stands on its own — it doesn't depend on the section list/detail-view rework in
User Story 1 to deliver value, but is lower priority because it's a naming clarification, not a new
capability.

**Independent Test**: Log in as each role (System Admin, Clinic Admin, Doctor, Patient) and confirm
their existing editable fields are presented under a "Basic Information" heading rather than
appearing unlabeled at the top of the page.

**Acceptance Scenarios**:

1. **Given** a user of any role opens Edit Profile, **When** the page loads, **Then** the group of
   fields previously shown without a section heading (first name, last name, email, date of birth,
   address, and their role's own additional fields) is now labeled "Basic Information."
2. **Given** a Patient (who has more than one section), **When** they view the section list from
   User Story 1, **Then** "Basic Information" appears in that list as one of the sections, with its
   own completion checkmark once its required fields — including Biological Sex and Personal Phone
   — are filled in.
3. **Given** a System Admin, Clinic Admin, or Doctor (each of whom has only this one section) opens
   Edit Profile, **When** the page loads, **Then** they see their fields directly under the "Basic
   Information" heading, without requiring a section list with only one, always-selected entry.

---

### Edge Cases

- What happens if a Patient switches sections while a save is still in progress for the section
  they're leaving? The in-flight save completes or fails on its own terms; switching sections does
  not cancel it, but the detail area no longer shows that section's fields once the user has
  navigated away from it.
- What happens if a section's save fails (e.g., a server error)? The same error handling already in
  place for that section today applies unchanged — this feature does not alter save behavior, only
  how sections are navigated and displayed.
- What happens the very first time a brand-new Patient (with nothing yet entered beyond what the
  Clinic Admin provided at onboarding) opens Edit Profile? The section list shows Basic Information
  without a checkmark (Biological Sex/Personal Phone still outstanding) and every other section
  without a checkmark, with Basic Information selected by default.
- What happens once every section is complete? Every section in the list shows a checkmark; the
  existing overall "profile complete" messaging (Feature 016) continues to apply unchanged.
- What happens for a role with only one section (System Admin, Clinic Admin, Doctor)? Per User Story
  2, no section list is required — their one section's fields are shown directly under the "Basic
  Information" heading, matching today's page structure for these roles.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: For any role whose Edit Profile page has more than one section (today, this is Patient
  only, per FR-002), the system MUST present the page as two areas: a list of that profile's
  sections, and a detail area showing only the currently-selected section's fields.
- **FR-002**: The section list MUST include one entry for each section the Patient's profile
  currently has: Basic Information, Emergency Contact, Insurance & Financial Responsibility,
  Clinical History & Health Intake, and Legal Consents & Policy Acknowledgments.
- **FR-003**: Selecting a section in the list MUST replace the detail area's contents with that
  section's own fields; only one section's fields are visible in the detail area at a time.
- **FR-004**: On first opening the Edit Profile page, the system MUST have one section already
  selected (Basic Information) so the detail area is never blank.
- **FR-005**: The system MUST visually indicate, next to each section in the list, whether that
  section is currently complete (a green checkmark) or not (no checkmark), using the same
  completeness rule already established for that section (Feature 016) — this feature does not
  change what makes any section complete, only how that state is displayed.
- **FR-006**: The section list's checkmarks MUST reflect the current state of each section's data at
  all times the list is visible, including immediately after a section is saved, without requiring
  the page to be reloaded.
- **FR-007**: Each section's Save action MUST continue to save only that section's own fields,
  independently of every other section, exactly as each section is already saved today — this
  feature changes how sections are navigated and displayed, not how or when they are saved.
- **FR-008**: Switching from one section to another MUST NOT implicitly save unsaved changes in the
  section being left — those changes are discarded unless the user explicitly saves that section
  first, consistent with how unsaved changes are already handled elsewhere in this application.
- **FR-009**: The group of fields presented without a section label on today's Edit Profile page —
  first name, last name, email, date of birth, address, and each role's own additional fields
  (Doctor's specialty; a Patient's Biological Sex and Personal Phone) — MUST be labeled "Basic
  Information" for every role.
- **FR-010**: For a role whose Edit Profile page has only one section (System Admin, Clinic Admin,
  Doctor), the system MUST present that section's fields directly under the "Basic Information"
  heading; it is not required to present a section list containing only one, always-selected entry.
- **FR-011**: The redesigned page MUST visually follow this application's own existing design
  language (established colors, typography, and card/spacing conventions already used elsewhere in
  the app) rather than reproducing the exact visual style of the reference mockup used to describe
  this feature — the mockup illustrates the section-list-plus-detail-view navigation pattern and the
  completion-checkmark concept only.
- **FR-012**: This feature MUST NOT change which fields exist in any section, what is required for a
  section to be considered complete, how a Patient's overall profile-completion status is computed,
  or the existing gate preventing a Patient with an incomplete profile from scheduling an appointment
  (Feature 016) — this is a navigation and presentation change only.

### Key Entities

- **Profile Section**: A named, independently-selectable division of a user's Edit Profile page
  (e.g., Basic Information, Insurance & Financial Responsibility). Every role has at least the Basic
  Information section; a Patient has four more (Emergency Contact, Insurance & Financial
  Responsibility, Clinical History & Health Intake, Legal Consents & Policy Acknowledgments — all
  introduced by Feature 016). Each section has its own completion state, shown as a checkmark when
  complete, reusing the completeness rule already established for that section rather than
  introducing a new one. This feature does not change what a Profile Section contains — only how the
  set of them is navigated and how each one's completion is displayed.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: A Patient can identify which of their profile's sections are already complete within 5
  seconds of opening Edit Profile, without needing to open or scroll through any individual section.
- **SC-002**: Selecting any section from the list shows that section's fields, and only that
  section's fields, 100% of the time.
- **SC-003**: Saving a section succeeds or fails under exactly the same conditions as before this
  redesign — 0% change in save outcomes for identical input, since this feature introduces no change
  to any section's save behavior or completeness rule.
- **SC-004**: A completed section's checkmark appears in the section list within the same page view,
  with no reload, in 100% of saves that make a section newly complete.
- **SC-005**: In a visual review, the redesigned page is judged consistent with the rest of the
  application's established design language, with no reviewer identifying it as a one-off style
  copied from the reference mockup.
- **SC-006**: 100% of roles can still view and edit every field they could edit before this
  redesign (name, date of birth, address, and their role's own additional fields), now presented
  under the "Basic Information" label.

## Assumptions

- The reference mockup illustrates the navigation pattern only — a section list with completion
  checkmarks next to a detail panel showing one section at a time. Its exact colors, spacing,
  iconography, and its four example section names ("Basic Profile," "Insurance," "Address Details,"
  "Medical History") are illustrative, not literal requirements. The actual sections are this
  application's existing five (Basic Information, plus Feature 016's Emergency Contact, Insurance &
  Financial Responsibility, Clinical History & Health Intake, and Legal Consents & Policy
  Acknowledgments), and the actual visual design follows this application's own established design
  language (Constitution Principle III), not the mockup's.
- The section-list/detail-view layout is introduced only where a role actually has more than one
  section — today, that's Patient alone (five sections). System Admin, Clinic Admin, and Doctor each
  have exactly one section (Basic Information) today, so their Edit Profile page continues to
  present that section's fields directly, just under the new "Basic Information" heading, rather
  than gaining a section list with a single, always-selected entry. If a future feature adds a
  second section for one of these roles, the same list/detail pattern is expected to extend to them
  naturally, without redesigning this feature's foundation.
- "Basic Information" replaces the currently-unlabeled block of fields at the top of today's Edit
  Profile page as a single section — it is not split into further sub-sections (e.g., address does
  not become its own separate section) — since the request describes renaming this existing block,
  not restructuring its fields.
- Determining a section's completion state reuses the completeness rules Feature 016 already
  established for each section (e.g., Insurance is complete when its required fields are filled in
  or explicitly marked not applicable). This feature does not redefine what "complete" means for any
  section — only how that state is surfaced to the user.
- Switching sections with unsaved changes discards those changes unless saved first, consistent with
  how this application already treats unsaved edits when a user navigates away without saving
  (Feature 011's Edge Cases).
- The overall profile-completion status message and the scheduling-eligibility gate it drives
  (Feature 016 FR-019/FR-020/FR-025) are unaffected by this feature; this feature only changes how
  the Edit Profile page is navigated and how each section's own completion is surfaced within it.
