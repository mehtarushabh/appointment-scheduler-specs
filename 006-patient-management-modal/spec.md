# Feature Specification: Patient Management (List, Detail, and Modal Add)

**Feature Branch**: `006-patient-management-modal`

**Created**: 2026-08-20

**Status**: Draft

**Input**: User description: "Feature -06: Add patient. Once a clinic logs in, he has the ability to add patients. He needs to click on the patients tab. this will take him to the patients page. In the patients page, all patients will be listed as a table. In the table all patients basic info will be displayed \"First name\" & last name. On clicking on the row, the details of the patient will be shown. There will be a button on top right of the page called, add a new patient. A pop up will open with the fields to be added and user will be able to add a patient. A confirmation popup will come after adding all fields and that will create a patient in the system."

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Clinic Admin sees the patient's full detail by clicking their row (Priority: P1)

As a Clinic Admin, when I click a patient's row in my clinic's Patients table, I want to see that
patient's full details, so I can check their information without leaving the Patients page or
hunting for a separate detail screen.

**Why this priority**: This is the one piece of today's Patients page that is entirely missing —
rows currently do nothing when clicked. It is also a prerequisite-free, independently valuable
improvement to the page that already exists.

**Independent Test**: Log in as a Clinic Admin, open the Patients page (already listing name and
email per the existing table), click any row, and confirm the patient's full details appear
without navigating away from the Patients page.

**Acceptance Scenarios**:

1. **Given** a Clinic Admin is on the Patients page with at least one patient listed, **When** they
   click a patient's row, **Then** that patient's full details (first name, last name, email, date
   of birth, address) are shown, without navigating away from the Patients page.
2. **Given** a patient's row is expanded showing their details, **When** the Clinic Admin clicks
   that row again, **Then** the detail view collapses.
3. **Given** multiple patient rows are expanded at once, **When** the Clinic Admin views the page,
   **Then** each row expands and collapses independently of the others, consistent with the
   row-expansion pattern already used on the System Admin's Registered Clinics table (Feature 003)
   and the Doctors page (Feature 005).

---

### User Story 2 - Clinic Admin adds a patient from a pop-up without leaving the Patients page (Priority: P1)

As a Clinic Admin, when I click "Add a new patient" at the top right of the Patients page, I want a
pop-up with the patient's fields to appear right there, so I can add a patient without being taken
to a separate full-page form and losing my place on the Patients list.

**Why this priority**: This directly replaces today's behavior (there is no discoverable way to
reach the existing full-page add-patient form at all) with the pop-up flow the requester
specifically described, and patient registration is the core action this page exists to support.

**Independent Test**: Log in as a Clinic Admin, open the Patients page, click "Add a new patient,"
fill in the pop-up's fields with valid data, submit, and confirm a new patient is created and
appears in the Patients table — all without a full-page navigation away from the Patients page.

**Acceptance Scenarios**:

1. **Given** a Clinic Admin is on the Patients page, **When** they click "Add a new patient" at the
   top right, **Then** a pop-up opens over the Patients page containing fields for the patient's
   first name, last name, email, date of birth, and address.
2. **Given** the "Add a new patient" pop-up is open, **When** the Clinic Admin submits it without
   filling a required field, **Then** the pop-up stays open and identifies the missing/invalid
   field(s), consistent with existing onboarding validation (Feature 001, FR-014).
3. **Given** the Clinic Admin has filled every required field with valid data, **When** they submit
   the pop-up's fields, **Then** the fields form closes and a confirmation screen appears showing
   every value the Clinic Admin just entered, with no patient created yet — matching the
   fields-then-confirm pop-up pattern already established for Doctors (Feature 005).
4. **Given** the confirmation screen is showing the entered values, **When** the Clinic Admin
   clicks "Confirm," **Then** the patient is created (or, per FR-007 below, linked to an existing
   Patient account if the email already belongs to one), the confirmation screen closes, the
   Patients table updates to include the patient, and a success confirmation is shown, consistent
   with the existing toast feedback mechanism (Feature 004).
5. **Given** the confirmation screen is showing the entered values, **When** the Clinic Admin
   instead chooses to go back or cancel, **Then** no patient is created or linked; going back MUST
   return them to the fields with their previously entered values still filled in, and canceling
   MUST close the whole pop-up with no patient created.
6. **Given** the Clinic Admin confirms and the submission is rejected (e.g., the email belongs to an
   existing account that is not a Patient), **When** the rejection is returned, **Then** the pop-up
   shows the failure reason without discarding the entered fields, consistent with existing
   onboarding error handling (Feature 001) and toast feedback (Feature 004).
7. **Given** the "Add a new patient" pop-up is open (fields step or confirmation step), **When** the
   Clinic Admin dismisses it (e.g., clicks outside it or a close/cancel control) without confirming,
   **Then** it closes with no patient created and the Patients page is unchanged.

---

### User Story 3 - Clinic Admin reaches the Patients page and sees every patient's basic info at a glance (Priority: P2)

As a Clinic Admin, after logging in I click the "Patients" tab and land on a page listing every
patient in my clinic with at least their first and last name visible in the table, so I can scan
who is already registered before deciding to view details or add someone new.

**Why this priority**: The Patients tab, its page, and a basic table already exist today (Feature
001/003) — this story mainly reconfirms that baseline still holds once Stories 1 and 2 change how
the page behaves, so it is validated last even though it describes the entry point.

**Independent Test**: Log in as a Clinic Admin, click "Patients" in the title bar, and confirm the
Patients page loads showing a table where every row shows at least the patient's first and last
name.

**Acceptance Scenarios**:

1. **Given** a Clinic Admin is logged in, **When** they click "Patients" in the title bar, **Then**
   they are taken to the Patients page.
2. **Given** the Clinic Admin is on the Patients page, **When** the page loads, **Then** every
   patient associated with their clinic is listed in a table showing at least each patient's first
   and last name.
3. **Given** the Clinic Admin's clinic has no patients yet, **When** the Patients page loads,
   **Then** a clear empty state is shown instead of an empty or missing table.

---

### Edge Cases

- What happens when the Clinic Admin submits a patient whose email already belongs to a Patient
  registered at a different clinic? Per Feature 001 (FR-007), the existing Patient account is
  linked to this clinic instead of a duplicate being created; the pop-up's success toast and the
  Patients table both reflect the patient as now associated with this clinic, the same as it does
  today for the existing full-page form.
- What happens when the Clinic Admin submits a patient whose email belongs to an existing Doctor,
  Clinic Admin, or System Admin (a different role)? The submission is rejected with a clear reason
  (Feature 001 Edge Cases), shown in the pop-up per Acceptance Scenario 6 above.
- What happens if the Clinic Admin clicks "Add a new patient" while a row's detail view is
  expanded? The pop-up opens normally; the expanded row's state is not required to be preserved
  once the pop-up closes.
- What happens if patient creation/linking fails after the Clinic Admin has confirmed
  (network/server error unrelated to validation)? The pop-up MUST show the failure and allow the
  Clinic Admin to retry without re-entering all fields from scratch.
- What happens on a very small screen where the pop-up's fields don't fit comfortably? The pop-up
  MUST remain usable (e.g., scrollable) rather than clipping fields off-screen.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The system MUST let a Clinic Admin reach a Patients page by clicking a "Patients"
  link, consistent with the existing navigation (Feature 003).
- **FR-002**: The Patients page MUST list every patient associated with the Clinic Admin's own
  clinic in a table, showing at least each patient's first name and last name.
- **FR-003**: Clicking a patient's row MUST expand that row in place to show the patient's full
  details (first name, last name, email, date of birth, address), without navigating away from the
  Patients page; clicking it again MUST collapse it. Multiple rows MUST be expandable independently
  and simultaneously.
- **FR-004**: The Patients page MUST show an "Add a new patient" control at the top right of the
  page.
- **FR-005**: Clicking "Add a new patient" MUST open a pop-up, over the Patients page, containing
  fields for every value required to register a patient (first name, last name, email, date of
  birth, address), without navigating to a separate page.
- **FR-006**: The pop-up MUST validate required fields and reject submission with missing or
  invalid data, identifying the specific field(s) in error, consistent with existing onboarding
  validation (Feature 001, FR-014).
- **FR-007**: Upon the Clinic Admin submitting a complete, valid set of fields from the pop-up, the
  system MUST show a confirmation screen summarizing every value the Clinic Admin entered, with no
  patient created or linked yet at that point — matching the confirm-before-create pattern
  established for Doctors (Feature 005, FR-007).
- **FR-007a**: The confirmation screen MUST offer a "Confirm" action that submits exactly the
  values shown (creating a new Patient, or linking an existing Patient account with a matching
  email to this clinic, per Feature 001 FR-007), and a way to go back to the fields (preserving
  what was entered) or cancel the whole pop-up without creating or linking a patient.
- **FR-008**: Once the Clinic Admin clicks "Confirm" and the patient is successfully created or
  linked, the system MUST close the pop-up, update the Patients table to include the patient, and
  show a success confirmation consistent with the existing toast feedback mechanism (Feature 004).
- **FR-009**: If the submission fails after the Clinic Admin confirms (e.g., the email belongs to
  an existing non-Patient account), the system MUST show the failure reason without discarding the
  fields they already entered, so the Clinic Admin can correct and retry rather than starting over,
  consistent with existing toast feedback (Feature 004).
- **FR-010**: The Clinic Admin MUST be able to dismiss the "Add a new patient" pop-up, at either the
  fields step or the confirmation step, without creating or linking a patient, leaving the Patients
  table unchanged.
- **FR-011**: If the Clinic Admin's clinic has no patients yet, the Patients page MUST show a clear
  empty state instead of an empty or missing table.

### Key Entities

- **Patient** (existing entity, Feature 001): a User Account with First Name, Last Name, Email, Date
  of Birth, and Address, that may be associated with one or more Clinics. This feature changes how
  a Clinic Admin views and registers Patients for their own clinic; it does not change the Patient
  entity's fields or the existing create-or-link onboarding rule (Feature 001, FR-007).

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: A Clinic Admin can view any of their clinic's patients' full details within one click
  from the Patients page (click the row).
- **SC-002**: A Clinic Admin can add a new patient entirely from the Patients page — opening the
  pop-up, entering details, and confirming — without a single full-page navigation, in under 2
  minutes (consistent with existing onboarding timing, Feature 001 SC-002).
- **SC-003**: 100% of attempts to add a patient with missing/invalid fields or an email already
  belonging to a non-Patient account are rejected with a clear, actionable message shown to the
  Clinic Admin.
- **SC-004**: 100% of successful patient additions (whether newly created or linked from another
  clinic) result in the patient appearing in the Patients table without a manual page refresh.

## Assumptions

- "Clinic" in the requester's description refers to a Clinic Admin, the existing role (Feature 001)
  responsible for registering Patients; no new role is introduced.
- The row-click detail view follows the same in-place row-expansion pattern already established for
  the System Admin's Registered Clinics table (Feature 003) and the Doctors page (Feature 005),
  rather than navigating to a separate detail page or opening another pop-up, for consistency with
  the application's existing interaction patterns.
- The confirm-before-create pop-up flow (fields step, then an explicit review/confirm step the
  Clinic Admin must approve before the patient is actually created) follows the same pattern
  established for and confirmed with the requester on the Doctors page (Feature 005), rather than
  creating the patient immediately on submit or using a lightweight yes/no prompt without a field
  review. Since this exact ambiguity was already resolved for the near-identical Doctors feature,
  it is not re-raised as a new clarification here.
- This feature replaces the current full-page "Add a new patient" form/route — which has no
  discoverable link pointing to it today — with the pop-up flow described here; the underlying
  onboarding rules, required fields, create-or-link behavior, and error conditions (Feature 001)
  are unchanged — only how the Clinic Admin reaches and interacts with that flow changes.
- The pop-up's success/failure feedback continues to use the shared toast notification mechanism
  established in Feature 004, extended to work from within a pop-up rather than a full-page form.
- The expanded row detail and the pop-up's confirmation step do not show which other clinics a
  linked Patient is associated with — only this clinic's relationship to the patient, consistent
  with Feature 001's clinic-scoped visibility rule (FR-010). Surfacing a patient's other clinic
  associations to a Clinic Admin is out of scope for this feature.
- Visual styling of the new pop-up and expanded row detail follows the shared Material theme
  established in Feature 002, consistent with every other screen.
