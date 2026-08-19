# Feature Specification: Foundation & User Onboarding

**Feature Branch**: `001-foundation-user-onboarding`

**Created**: 2026-08-18

**Status**: Draft

**Input**: User description: "Feature APP-1: Foundation and skeleton — Creating a new appointment scheduling app. This app is for users to log in and schedule appointment with clinics and doctors. Types of users: System admin, Patient, clinic admin, doctors. A clinic needs to onboard into the system, that is done by the system admin. once the clinic is onboarded a clinic admin user is created. This clinic admin user can now onboard doctors onto the system. A clinic admin can also onboard patients into the system. A patient which is onboarded into the system may previously be onboarded to another system, in that case, the patient will be assigned to those multiple clinic. 1 system admin users can only be created with a db script. System admins can onboard clinics, along with 1 clinic admin. Clinic admins can onboard other clinic admins for the same clinic, doctors and patients. A patient can be assigned to multiple clinics."

## Clarifications

### Session 2026-08-18

- Q: Must a new user change their system-generated password the first time they log in, or is changing it simply available whenever they choose? → A: Optional — user may keep using the emailed password indefinitely, or change it anytime; changing is never mandated.
- Q: Does a clinic's Registered ID need to be unique across the whole system, or can two different clinics share the same Registered ID? → A: Unique system-wide — it is a government-issued ID, so two clinics cannot share the same Registered ID.
- Q: If a new user account is created successfully but the system fails to send the welcome email containing their password, what should happen? → A: Account is still created; the onboarding admin can trigger a resend of the welcome email.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - System Admin Onboards a Clinic (Priority: P1)

A system admin brings a new clinic into the system by registering the clinic's details and creating its first clinic admin account in a single action. Without this, no clinic, doctor, patient, or appointment can exist in the system, so this is the foundational entry point for everything else.

**Why this priority**: This is the root of the onboarding hierarchy. Every other user story depends on at least one clinic and clinic admin existing first.

**Independent Test**: A system admin can log in, submit a new clinic's details plus a clinic admin's details, and verify that the clinic record exists and the new clinic admin can log in and see only that clinic's context.

**Acceptance Scenarios**:

1. **Given** a system admin is logged in, **When** they submit a new clinic's details along with a name and email for the clinic's first clinic admin, **Then** the system creates the clinic record and a clinic admin account linked to that clinic, and the clinic admin can subsequently log in.
2. **Given** a system admin attempts to onboard a clinic using a clinic admin email address that is already in use by any existing user, **When** they submit the form, **Then** the system rejects the submission and explains that the email is already in use.
3. **Given** a system admin is logged in, **When** they view the list of clinics, **Then** they see every clinic that has been onboarded into the system.

---

### User Story 2 - Clinic Admin Onboards a Doctor (Priority: P2)

A clinic admin adds a doctor to their own clinic so the doctor can be scheduled for appointments.

**Why this priority**: Doctors must exist in the system before patients can book appointments with them, making this a prerequisite for the core scheduling value of the app, but it depends on User Story 1 having created the clinic admin first.

**Independent Test**: A clinic admin can log in, submit a new doctor's details, and verify the doctor appears in that clinic's doctor list and can log in.

**Acceptance Scenarios**:

1. **Given** a clinic admin is logged in, **When** they submit a new doctor's details, **Then** the system creates a doctor account associated with that clinic admin's clinic, and the doctor can subsequently log in.
2. **Given** a clinic admin attempts to onboard a doctor using an email already in use by any existing user, **When** they submit the form, **Then** the system rejects the submission and explains that the email is already in use.
3. **Given** a clinic admin is logged in, **When** they view their clinic's doctor list, **Then** they see only doctors belonging to their own clinic, not doctors from other clinics.

---

### User Story 3 - Clinic Admin Onboards a Patient, Including Patients Known to Other Clinics (Priority: P3)

A clinic admin registers a patient with their clinic. If the patient's email already exists in the system (because another clinic previously onboarded that same person), the system links the existing patient account to this clinic instead of creating a duplicate, so the patient ends up associated with multiple clinics under one account.

**Why this priority**: Patients are required before appointments can be scheduled, and correctly handling patients shared across clinics avoids duplicate records — a problem that gets progressively harder to clean up the longer it's deferred, but it is not required to prove out the core onboarding hierarchy the way User Stories 1 and 2 are.

**Independent Test**: A clinic admin can onboard a brand-new patient and confirm the patient appears in their clinic's patient list; a second clinic admin can then "onboard" a patient using the same email and confirm the existing patient is now linked to both clinics rather than duplicated.

**Acceptance Scenarios**:

1. **Given** a clinic admin is logged in and the submitted patient email does not yet exist in the system, **When** they submit the new patient's details, **Then** the system creates a new patient account associated with that clinic.
2. **Given** a clinic admin is logged in and the submitted patient email already exists in the system under a different clinic, **When** they submit the patient's details, **Then** the system associates the existing patient account with this clinic as well, without creating a duplicate patient record.
3. **Given** a patient is associated with multiple clinics, **When** the patient logs in, **Then** they can see and select among all clinics they are associated with.
4. **Given** a clinic admin is logged in, **When** they view their clinic's patient list, **Then** they see only patients associated with their own clinic.

---

### User Story 4 - Clinic Admin Onboards Another Clinic Admin (Priority: P4)

A clinic admin adds another clinic admin to their own clinic, so administrative work for that clinic can be shared among multiple people.

**Why this priority**: Useful for clinics with more than one administrator, but the system is fully usable with a single clinic admin per clinic, so this is the least critical of the four onboarding paths.

**Independent Test**: A clinic admin can log in, submit a new clinic admin's details, and verify the new clinic admin account is linked to the same clinic and can log in with the same administrative capabilities.

**Acceptance Scenarios**:

1. **Given** a clinic admin is logged in, **When** they submit a new clinic admin's details, **Then** the system creates a clinic admin account associated with the same clinic, and the new clinic admin can subsequently log in with the same onboarding capabilities.
2. **Given** a clinic admin attempts to onboard a clinic admin using an email already in use by any existing user, **When** they submit the form, **Then** the system rejects the submission and explains that the email is already in use.

---

### Edge Cases

- What happens when a system admin submits a clinic with missing or invalid required details (e.g., malformed email)? The system must reject the submission and clearly identify the invalid field(s).
- What happens when a clinic admin tries to onboard a patient using an email that belongs to an existing doctor, clinic admin, or system admin (i.e., the same email but a different role)? The system must reject the submission, since one email may not be shared across different user roles.
- What happens when a clinic is onboarded but the initial clinic admin account creation fails partway through? The system must not leave an orphaned clinic with no clinic admin.
- What happens when the only system admin account is unavailable (e.g., locked out)? Out of scope for this feature — system admin account recovery is a database-level operation, not an application feature.
- How does the system behave if a clinic admin tries to view or manage a doctor or patient that does not belong to their clinic (e.g., by guessing an identifier)? The system must deny access.
- What happens when a system admin submits a Registered ID that is already used by another clinic? The system must reject the submission and explain that the Registered ID is already in use.
- What happens when the welcome email containing a new user's password fails to send? The account is still created; the onboarding admin can trigger a resend of the welcome email.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The system MUST support four distinct user roles: System Admin, Clinic Admin, Doctor, and Patient, each with a distinct set of permitted actions as described in this specification.
- **FR-002**: The system MUST prevent creation of System Admin accounts through any application feature; System Admin accounts are provisioned only through a direct database operation performed outside the running application.
- **FR-003**: The system MUST allow a System Admin to onboard a new clinic by capturing the clinic's details together with the details of that clinic's first Clinic Admin, creating both the clinic and the Clinic Admin account in one action.
- **FR-004**: The system MUST allow a Clinic Admin to onboard a Doctor, associating the new Doctor account with that Clinic Admin's clinic.
- **FR-005**: The system MUST allow a Clinic Admin to onboard another Clinic Admin, associating the new account with the same clinic.
- **FR-006**: The system MUST allow a Clinic Admin to onboard a Patient, associating the Patient with that Clinic Admin's clinic.
- **FR-007**: When a Clinic Admin onboards a Patient whose email address already exists in the system as a Patient, the system MUST associate the existing Patient account with the additional clinic rather than create a duplicate Patient record, resulting in that Patient being associated with multiple clinics.
- **FR-008**: The system MUST treat email address as the unique identifier for matching an onboarded Patient to an existing Patient account across clinics.
- **FR-009**: The system MUST enforce that each email address is associated with exactly one user account across all roles system-wide; onboarding a user with an email already registered to any account (of any role) MUST be rejected with a clear error.
- **FR-010**: The system MUST restrict a Clinic Admin's view of Doctors and Patients to only those associated with their own clinic.
- **FR-011**: The system MUST restrict a Doctor account to belonging to exactly one clinic — the clinic that onboarded them.
- **FR-012**: The system MUST restrict a Clinic Admin account to belonging to exactly one clinic — the clinic that onboarded them (or that they were onboarded into).
- **FR-013**: A Patient account MUST be able to be associated with more than one clinic simultaneously, and the Patient MUST be able to see all clinics they are associated with.
- **FR-014**: The system MUST validate required fields for every onboarding action (clinic, clinic admin, doctor, patient) per FR-017 through FR-019 and reject submissions with missing or invalid data, identifying the specific field(s) in error.
- **FR-015**: The system MUST record, for every account, which role it holds and which clinic(s) it is associated with, so that access to clinic-scoped data can be correctly restricted.
- **FR-016**: The system MUST ensure that onboarding a clinic (FR-003) either succeeds completely (clinic and its first Clinic Admin both created) or fails completely with no partial clinic or account left behind.
- **FR-017**: The system MUST capture the following fields for every onboarded user account (Clinic Admin, Doctor, Patient): First Name, Last Name, Email, Date of Birth, and Address (address line 1, address line 2, city, state, zip, country).
- **FR-018**: The system MUST capture the following fields when a System Admin onboards a Clinic: Clinic Name, Address (address line 1, address line 2, city, state, zip, country), Registered ID, and the first Clinic Admin's user details (per FR-017).
- **FR-018a**: The system MUST enforce that a Clinic's Registered ID (a government-issued identifier) is unique system-wide; onboarding a Clinic with a Registered ID already used by another Clinic MUST be rejected with a clear error.
- **FR-019**: The system MUST capture a Specialty value for every onboarded Doctor, in addition to the standard user fields in FR-017.
- **FR-020**: The system MUST automatically generate a password when any user account (Clinic Admin, Doctor, Patient) is created and deliver it to the new user by email; the onboarding admin MUST NOT be able to set or view the initial password.
- **FR-020a**: Account creation MUST succeed even if the welcome email fails to send. The system MUST allow the onboarding admin (System Admin for a Clinic Admin they created, or Clinic Admin for a Doctor/Patient/Clinic Admin they created) to trigger a resend of the welcome email for that account.
- **FR-021**: The system MUST allow a logged-in user to change their own password at any time; changing the password MUST NOT be a mandatory or forced step at any login, including the first login after onboarding.
- **FR-022**: The system MUST treat a user's email address as immutable once the account is created; no user or admin action may change it.

### Key Entities

- **User Account**: A login-capable identity with First Name, Last Name, a unique and immutable Email (used as the username), a Date of Birth, an Address (line 1, line 2, city, state, zip, country), a system-generated password (changeable by the user after login), and exactly one role (System Admin, Clinic Admin, Doctor, or Patient). Every other entity in this spec (Clinic Admin, Doctor, Patient) represents a User Account with role-specific additions and associations.
- **System Admin**: A User Account with system-wide authority to onboard clinics; not creatable through the application, only through a direct database operation.
- **Clinic**: An onboarded organization with a Clinic Name, Address (line 1, line 2, city, state, zip, country), and Registered ID. A Clinic has one or more Clinic Admins, zero or more Doctors, and zero or more associated Patients.
- **Clinic Admin**: A User Account associated with exactly one Clinic, able to onboard Doctors, Patients, and additional Clinic Admins for that same Clinic.
- **Doctor**: A User Account associated with exactly one Clinic, with an additional Specialty field, onboarded by that Clinic's Clinic Admin.
- **Patient**: A User Account that may be associated with one or more Clinics. A Patient is first created when any Clinic Admin onboards them; subsequent onboarding of the same email by a different Clinic Admin adds an additional Clinic association to the same Patient account rather than creating a new one.
- **Clinic-Patient Association**: The relationship connecting a Patient to a Clinic they are registered with; a Patient may have multiple such associations, one per Clinic.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: A System Admin can fully onboard a new clinic (clinic details plus its first Clinic Admin) in under 3 minutes.
- **SC-002**: A Clinic Admin can onboard a new Doctor or a new Patient in under 2 minutes.
- **SC-003**: 100% of attempts to onboard a user with an email address already in use by another account are rejected with a clear, actionable error message.
- **SC-004**: 100% of Patients onboarded by a second clinic using an email that matches an existing Patient are linked to the existing account with zero duplicate Patient records created.
- **SC-005**: Clinic Admins, Doctors, and Patients can only ever see or act on data belonging to their own clinic association(s), verified across 100% of tested cross-clinic access attempts being denied.
- **SC-006**: The system supports at least 100 clinics, each with their own independent set of Clinic Admins, Doctors, and Patients, without data from one clinic becoming visible to another.

## Assumptions

- Each user account (System Admin, Clinic Admin, Doctor, Patient) authenticates with an email address and password; no third-party/social login is in scope for this foundation feature.
- A Doctor and a Clinic Admin each belong to exactly one clinic. Only Patients can be associated with multiple clinics, per the explicit requirement in the feature description.
- Patient matching across clinics is performed by exact email address match. This spec does not cover fuzzy/identity matching (e.g., matching by name and date of birth when emails differ).
- Deactivating, suspending, editing, or removing already-onboarded accounts (System Admin, Clinic Admin, Doctor, Patient) or clinics is out of scope for this foundation feature; this feature covers account/clinic creation (onboarding) only.
- A single email address is unique across the entire system regardless of role — the same email cannot be used for, e.g., both a Doctor account and a Patient account.
- This specification covers the underlying user/role/clinic onboarding model only. The actual login screen, role-specific home pages, and appointment scheduling flow are covered by separate features (APP-2 through APP-7) and are not detailed here.
- Address line 2 is optional; address line 1, city, state, zip, and country are required. Date of Birth is required for all roles onboarded through the application (Clinic Admin, Doctor, Patient).
