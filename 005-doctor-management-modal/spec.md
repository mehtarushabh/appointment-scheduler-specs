# Feature Specification: Doctor Management (List, Detail, and Modal Add)

**Feature Branch**: `005-doctor-management-modal`

**Created**: 2026-08-19

**Status**: Draft

**Input**: User description: "Feature -04: Add doctor. Once a clinic logs in, he has the ability to add doctors. He needs to click on the doctors tab. this will take him to the doctors page. In the doctors page, all doctors will be listed as a table. In the table all doctors basic info will be displayed \"First name\" & last name. On clicking on the row, the details of the doctor will be shown. There will be a button on top right of the page called, add a new doctor. A pop up will open with the fields to be added and user will be able to add a doctor. A confirmation popup will come after adding all fields and that will create a doctor in the system."

## Clarifications

### Session 2026-08-19

- Q: When the requester says "a confirmation popup will come after adding all fields and that will create a doctor," which of these did they mean? → A: A review screen shows everything the Clinic Admin just entered; they must click a separate "Confirm" button before the doctor is actually created (not immediate creation with only a post-creation toast, and not a lightweight yes/no prompt without a field review).

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Clinic Admin sees the doctor's full detail by clicking their row (Priority: P1)

As a Clinic Admin, when I click a doctor's row in my clinic's Doctors table, I want to see that
doctor's full details, so I can check their information without leaving the Doctors page or hunting
for a separate detail screen.

**Why this priority**: This is the one piece of today's Doctors page that is entirely missing —
rows currently do nothing when clicked. It is also a prerequisite-free, independently valuable
improvement to the page that already exists.

**Independent Test**: Log in as a Clinic Admin, open the Doctors page (already listing name, email,
and specialty per the existing table), click any row, and confirm the doctor's full details appear
without navigating away from the Doctors page.

**Acceptance Scenarios**:

1. **Given** a Clinic Admin is on the Doctors page with at least one doctor listed, **When** they
   click a doctor's row, **Then** that doctor's full details (first name, last name, email, date of
   birth, address, specialty) are shown, without navigating away from the Doctors page.
2. **Given** a doctor's row is expanded showing their details, **When** the Clinic Admin clicks that
   row again, **Then** the detail view collapses.
3. **Given** multiple doctor rows are expanded at once, **When** the Clinic Admin views the page,
   **Then** each row expands and collapses independently of the others, consistent with the
   row-expansion pattern already used on the System Admin's Registered Clinics table (Feature 003).

---

### User Story 2 - Clinic Admin adds a doctor from a pop-up without leaving the Doctors page (Priority: P1)

As a Clinic Admin, when I click "Add a new doctor" at the top right of the Doctors page, I want a
pop-up with the doctor's fields to appear right there, so I can add a doctor without being taken to
a separate full-page form and losing my place on the Doctors list.

**Why this priority**: This directly replaces today's behavior (clicking "Doctors" onboarding
navigates to a separate full-page form) with the pop-up flow the requester specifically described,
and doctor creation is the core action this page exists to support.

**Independent Test**: Log in as a Clinic Admin, open the Doctors page, click "Add a new doctor,"
fill in the pop-up's fields with valid data, submit, and confirm a new doctor is created and appears
in the Doctors table — all without a full-page navigation away from the Doctors page.

**Acceptance Scenarios**:

1. **Given** a Clinic Admin is on the Doctors page, **When** they click "Add a new doctor" at the
   top right, **Then** a pop-up opens over the Doctors page containing fields for the doctor's
   first name, last name, email, date of birth, specialty, and address.
2. **Given** the "Add a new doctor" pop-up is open, **When** the Clinic Admin submits it without
   filling a required field, **Then** the pop-up stays open and identifies the missing/invalid
   field(s), consistent with existing onboarding validation (Feature 001, FR-014).
3. **Given** the Clinic Admin has filled every required field with valid data, **When** they submit
   the pop-up's fields, **Then** the fields form closes and a confirmation screen appears showing
   every value the Clinic Admin just entered, with no doctor created yet.
4. **Given** the confirmation screen is showing the entered values, **When** the Clinic Admin clicks
   "Confirm," **Then** the doctor is created, the confirmation screen closes, the Doctors table
   updates to include the new doctor, and a success confirmation is shown, consistent with the
   existing toast feedback mechanism (Feature 004).
5. **Given** the confirmation screen is showing the entered values, **When** the Clinic Admin
   instead chooses to go back or cancel, **Then** no doctor is created; going back MUST return them
   to the fields with their previously entered values still filled in, and canceling MUST close the
   whole pop-up with no doctor created.
6. **Given** the Clinic Admin confirms and the submission is rejected (e.g., an email already in use
   by another account), **When** the rejection is returned, **Then** the pop-up shows the failure
   reason without discarding the entered fields, consistent with existing onboarding error handling
   (Feature 001) and toast feedback (Feature 004).
7. **Given** the "Add a new doctor" pop-up is open (fields step or confirmation step), **When** the
   Clinic Admin dismisses it (e.g., clicks outside it or a close/cancel control) without confirming,
   **Then** it closes with no doctor created and the Doctors page is unchanged.

---

### User Story 3 - Clinic Admin reaches the Doctors page and sees every doctor's basic info at a glance (Priority: P2)

As a Clinic Admin, after logging in I click the "Doctors" tab and land on a page listing every
doctor in my clinic with at least their first and last name visible in the table, so I can scan who
is already onboarded before deciding to view details or add someone new.

**Why this priority**: The Doctors tab, its page, and a basic table already exist today (Feature
001/003) — this story mainly reconfirms that baseline still holds once Stories 1 and 2 change how
the page behaves, so it is validated last even though it describes the entry point.

**Independent Test**: Log in as a Clinic Admin, click "Doctors" in the title bar, and confirm the
Doctors page loads showing a table where every row shows at least the doctor's first and last name.

**Acceptance Scenarios**:

1. **Given** a Clinic Admin is logged in, **When** they click "Doctors" in the title bar, **Then**
   they are taken to the Doctors page.
2. **Given** the Clinic Admin is on the Doctors page, **When** the page loads, **Then** every doctor
   belonging to their clinic is listed in a table showing at least each doctor's first and last
   name.
3. **Given** the Clinic Admin's clinic has no doctors yet, **When** the Doctors page loads, **Then**
   a clear empty state is shown instead of an empty or missing table.

---

### Edge Cases

- What happens if the Clinic Admin clicks "Add a new doctor" while a row's detail view is expanded?
  The pop-up opens normally; the expanded row's state is not required to be preserved once the
  pop-up closes.
- What happens if doctor creation fails after the Clinic Admin has confirmed (network/server error
  unrelated to validation)? The pop-up (or its confirmation step) MUST show the failure and allow
  the Clinic Admin to retry without re-entering all fields from scratch.
- What happens if the Clinic Admin has zero doctors and clicks "Add a new doctor" for the very first
  one? The same pop-up flow applies; there is no special first-doctor case.
- What happens on a very small screen where the pop-up's fields don't fit comfortably? The pop-up
  MUST remain usable (e.g., scrollable) rather than clipping fields off-screen.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The system MUST let a Clinic Admin reach a Doctors page by clicking a "Doctors" link,
  consistent with the existing navigation (Feature 003).
- **FR-002**: The Doctors page MUST list every doctor belonging to the Clinic Admin's own clinic in
  a table, showing at least each doctor's first name and last name.
- **FR-003**: Clicking a doctor's row MUST expand that row in place to show the doctor's full
  details (first name, last name, email, date of birth, address, specialty), without navigating
  away from the Doctors page; clicking it again MUST collapse it. Multiple rows MUST be expandable
  independently and simultaneously.
- **FR-004**: The Doctors page MUST show an "Add a new doctor" control at the top right of the page.
- **FR-005**: Clicking "Add a new doctor" MUST open a pop-up, over the Doctors page, containing
  fields for every value required to onboard a doctor (first name, last name, email, date of birth,
  specialty, address), without navigating to a separate page.
- **FR-006**: The pop-up MUST validate required fields and reject submission with missing or invalid
  data, identifying the specific field(s) in error, consistent with existing onboarding validation
  (Feature 001, FR-014).
- **FR-007**: Upon the Clinic Admin submitting a complete, valid set of fields from the pop-up, the
  system MUST show a confirmation screen summarizing every value the Clinic Admin entered, with no
  doctor created yet at that point.
- **FR-007a**: The confirmation screen MUST offer a "Confirm" action that creates the doctor using
  exactly the values shown, and a way to go back to the fields (preserving what was entered) or
  cancel the whole pop-up without creating a doctor.
- **FR-008**: Once the Clinic Admin clicks "Confirm" and the doctor is successfully created, the
  system MUST close the pop-up, update the Doctors table to include the new doctor, and show a
  success confirmation consistent with the existing toast feedback mechanism (Feature 004).
- **FR-009**: If doctor creation fails after the Clinic Admin confirms (e.g., a duplicate email), the
  system MUST show the failure reason without discarding the fields they already entered, so the
  Clinic Admin can correct and retry rather than starting over, consistent with existing toast
  feedback (Feature 004).
- **FR-010**: The Clinic Admin MUST be able to dismiss the "Add a new doctor" pop-up, at either the
  fields step or the confirmation step, without creating a doctor, leaving the Doctors table
  unchanged.
- **FR-011**: If the Clinic Admin's clinic has no doctors yet, the Doctors page MUST show a clear
  empty state instead of an empty or missing table.

### Key Entities

- **Doctor** (existing entity, Feature 001): a User Account with First Name, Last Name, Email, Date
  of Birth, Address, and Specialty, associated with exactly one Clinic. This feature changes how a
  Clinic Admin views and creates Doctor records; it does not change the Doctor entity's fields or
  onboarding business rules.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: A Clinic Admin can view any of their clinic's doctors' full details within one click
  from the Doctors page (click the row).
- **SC-002**: A Clinic Admin can add a new doctor entirely from the Doctors page — opening the
  pop-up, entering details, and confirming — without a single full-page navigation, in under 2
  minutes (consistent with existing onboarding timing, Feature 001 SC-002).
- **SC-003**: 100% of attempts to add a doctor with missing/invalid fields or a duplicate email are
  rejected with a clear, actionable message shown to the Clinic Admin.
- **SC-004**: 100% of successful doctor additions result in the new doctor appearing in the Doctors
  table without a manual page refresh.

## Assumptions

- "Clinic" in the requester's description refers to a Clinic Admin, the existing role (Feature 001)
  responsible for onboarding Doctors; no new role is introduced.
- The row-click detail view follows the same in-place row-expansion pattern already established for
  the System Admin's Registered Clinics table (Feature 003, FR-010), rather than navigating to a
  separate detail page or opening another pop-up, since the requester's own wording ("the details
  ... will be shown" while staying on the table) matches that existing pattern most closely and it
  keeps the application's interaction patterns consistent.
- This feature replaces the current full-page "Add a new doctor" form/route with the pop-up flow
  described here; the underlying onboarding rules, required fields, and error conditions (Feature
  001) are unchanged — only how the Clinic Admin reaches and interacts with that flow changes.
- The pop-up's success/failure feedback continues to use the shared toast notification mechanism
  established in Feature 004 (light green/dark green border for success, red for failure),
  extended to work from within a pop-up rather than a full-page form.
- Visual styling of the new pop-up and expanded row detail follows the shared Material theme
  established in Feature 002, consistent with every other screen.
