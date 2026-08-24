# Feature Specification: Patient Onboarding & Profile Completion

**Feature Branch**: `016-patient-onboarding-profile`

**Created**: 2026-08-23

**Status**: Draft

**Input**: User description: "Patient Onboarding changes. When the clinic admin onboards a patient. They will only enter the email address of the patient. If the patient is existing, then it will pull up the patient basic info on screen and show it to the clinic admin. The message will say \"This patient already exists in the system, click Confirm to add this patient to this clinic\". If the patient does not exist the clinic admin will have to enter \"first name, last name, dob, biological sex, personal phone, and address\". We are adding 2 new fields to this: biological sex, personal phone. Basic user info fields are \"Email, first name, last name, dob and address for all types of users\". These are the only mandatory fields while creating the user. Once the patient is created the patient must log into their account. Go to the edit profile and completed the other fields. There will be a state for the patient profile. Once the user logs into their account and completes all the fields, then we will mark the patient as fully complete. Until then they cannot schedule appointments. Until then they can log in and only completed the other sections of the profile. This story adds new fields for the patient: Section 1 (Demographics & Contact Info, mandatory for all users): First Name, Last Name, DOB, Biological Sex, Personal Phone, Address. Section 2 (Emergency Contact Information, completed after login): Contact Full Name, Relationship to Patient, Primary Phone Number, Secondary Phone Number (optional). Section 3 (Insurance & Financial Responsibility, required): Insurance Payer Name, Policy/Member ID, Group Number (if applicable), Policyholder Name & Relationship, Policyholder DOB & Gender (auto-filled if Self). Section 4 (Clinical History & Health Intake, required): Current Medications, Known Allergies & Adverse Reactions (with severity), Personal Medical History, Family Medical History, Preferred Pharmacy Name. Section 5 (Legal Consents & Policy Acknowledgments, required to view and sign): Consent to Treat and Notice of Privacy Practices (NPP), each with an immutable acceptance record (document_version, timestamp, ip_address, user_agent, signature_data); document content is placeholder for now. Sections may be saved partially and completed later; only when all sections are complete is the patient marked fully complete and eligible to schedule appointments. If new fields, a new document version, or a new document are introduced later, previously-complete patients are marked incomplete again until they meet the new requirements, but their existing appointments are not cancelled."

## Clarifications

### Session 2026-08-23

- Q: Should Biological Sex and Personal Phone be required from the Clinic Admin when onboarding a new Patient, or supplied by the Patient themselves later? → A: Not required from the Clinic Admin. The new-patient form stays limited to the existing baseline (First Name, Last Name, Date of Birth, Address); the Patient supplies Biological Sex and Personal Phone themselves after logging in, as part of completing their profile. This applies to Patient onboarding only — Doctor and Clinic Admin onboarding are unaffected by this feature.
- Q: Once a Patient enters Emergency Contact, Insurance, Clinical History, and Legal Consent data (Sections 2-5), who besides the patient can view it? → A: Clinic Admins and Doctors can view the patient's entire profile, not just Sections 2-5 — Section 1 (Demographics & Contact, including Biological Sex and Personal Phone) is included too — scoped to any clinic the patient is associated with, consistent with the clinic-scoped visibility already applied to the rest of a Patient's information (Feature 001, FR-010).

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Clinic Admin Onboards a Patient by Email Lookup (Priority: P1)

As a Clinic Admin, when I start onboarding a patient I enter only their email address first, so the system can tell me whether this person is already a patient somewhere in the system before I re-enter information that might already exist.

**Why this priority**: This replaces today's single-step "fill every field, then confirm" patient onboarding (Feature 006) with an email-first lookup. It is the entry point every patient onboarded from this feature forward passes through, so nothing else in this spec can be exercised without it.

**Independent Test**: Log in as a Clinic Admin, start "Add a new patient," enter only an email address, and confirm the system branches correctly — a match-found confirmation for an email that already belongs to a Patient, or a full details form for an email that doesn't.

**Acceptance Scenarios**:

1. **Given** a Clinic Admin starts onboarding a patient, **When** they enter an email address that already belongs to an existing Patient account, **Then** the system displays that patient's basic information on file (first name, last name, date of birth, address, and Biological Sex/Personal Phone if the patient has already supplied them) on screen together with the message "This patient already exists in the system, click Confirm to add this patient to this clinic," without asking the admin to re-enter any of it.
2. **Given** the existing-patient match screen is shown, **When** the Clinic Admin clicks Confirm, **Then** the existing Patient account is associated with the Clinic Admin's clinic and no duplicate patient record is created.
3. **Given** a Clinic Admin enters an email address that does not match any existing Patient account, **When** they proceed, **Then** the system presents a form requiring First Name, Last Name, Date of Birth, and Address before the new patient account can be created; Biological Sex and Personal Phone are not collected on this form.
4. **Given** the Clinic Admin has filled in all required fields for a brand-new patient, **When** they submit, **Then** the system creates the new Patient account associated with their clinic, and the account starts with its profile marked incomplete — Biological Sex, Personal Phone, and Sections 2 through 5 are all still outstanding (see User Story 2).
5. **Given** a Clinic Admin enters an email address that belongs to an existing Doctor, Clinic Admin, or System Admin account (not a Patient), **When** they proceed, **Then** the system rejects the attempt and explains that the email belongs to a different type of account, consistent with existing cross-role email uniqueness (Feature 001, FR-009).
6. **Given** a Clinic Admin enters an email that already belongs to a Patient already associated with their own clinic, **When** they proceed, **Then** the system informs the admin the patient is already part of this clinic and does not create a duplicate association.

---

### User Story 2 - Patient Completes Their Profile After First Login (Priority: P2)

As a Patient logging in for the first time, I want to open my profile and fill in my emergency contact, insurance, and health information at my own pace — saving what I have and returning later — so I don't have to complete everything in one sitting before I can use my account.

**Why this priority**: This is the core new capability the feature exists to deliver: a patient-driven, resumable path to a complete profile. It depends on User Story 1 having created the account, but delivers the feature's primary value once it does.

**Independent Test**: Log in as a newly onboarded Patient, open the profile sections, fill in and save only some fields in one section, log out, log back in, and confirm those values are still there and the remaining sections are still open for completion.

**Acceptance Scenarios**:

1. **Given** a Patient logs in for the first time, **When** they view their profile, **Then** they see the Section 1 fields the Clinic Admin entered (first name, last name, date of birth, address) already filled in, Biological Sex and Personal Phone still required from them, and Sections 2 (Emergency Contact), 3 (Insurance & Financial Responsibility), and 4 (Clinical History & Health Intake) available to complete.
2. **Given** a Patient is filling in a section, **When** they save with only some of that section's fields completed, **Then** the system saves what was entered and lets them return later to finish it.
3. **Given** a Patient has no current medications or no known allergies, **When** they complete Section 4, **Then** they can explicitly indicate "none" for that part of the section instead of being blocked from completing it.
4. **Given** a Patient sets their Section 3 Policyholder Relationship to "Self," **When** the form updates, **Then** the Policyholder Date of Birth and Biological Sex/Gender fields are pre-filled from the patient's own Section 1 information.
5. **Given** a Patient has completed some but not all required sections, **When** they attempt to schedule an appointment, **Then** the system blocks the attempt and clearly explains that their profile must be fully complete first.
6. **Given** a Patient has completed every required field in Sections 1 through 4 and accepted every current Section 5 document (User Story 3), **When** the last requirement is satisfied, **Then** the system marks their profile fully complete and they become eligible to schedule appointments.
7. **Given** a Clinic Admin or Doctor at a clinic the patient is associated with opens that patient's record, **When** they view it, **Then** the patient's entire profile — Section 1 demographics as well as any Emergency Contact, Insurance, or Clinical History data the patient has entered — is visible to them, read-only.
8. **Given** a Patient's profile is incomplete, **When** they view their home page, **Then** the system displays a clear indicator that their profile is incomplete together with a direct path to complete it, and the primary "Schedule appointment" entry point is disabled rather than only rejecting the attempt after they've started it.

---

### User Story 3 - Patient Views and Signs Required Legal Consents (Priority: P3)

As a Patient completing my profile, I want to read each required legal document and explicitly accept it, so the clinic has my informed, recorded consent before I receive care.

**Why this priority**: Legal consent has distinct compliance requirements (an immutable audit trail) that the other sections don't, and scheduling cannot be unlocked without it — but it is one part of the broader profile-completion capability delivered by User Story 2, so it is sequenced after it.

**Independent Test**: Log in as a Patient with an incomplete profile, open Section 5, view a required document, accept it, and confirm the system records the acceptance and will not allow the document to be un-accepted or the record to be altered.

**Acceptance Scenarios**:

1. **Given** a Patient opens Section 5, **When** the section loads, **Then** they see both currently required documents ("Consent to Treat v1" and "Notice of Privacy Practices (NPP) v1") and can view the full content of each before accepting.
2. **Given** a Patient views a required document, **When** they accept it, **Then** the system permanently records the specific document and version accepted, the exact date and time of acceptance (in UTC), identifying information about the browser session used to accept it, and a representation of the patient's signature.
3. **Given** a Patient has accepted a document, **When** any user or administrator later looks at that acceptance record, **Then** it cannot be edited or deleted — it remains exactly as originally recorded.
4. **Given** a Patient has not yet accepted every currently required document, **When** the system evaluates their overall profile completeness, **Then** their profile is not marked fully complete regardless of how many other sections they've finished.
5. **Given** a Patient has accepted a Section 5 document, **When** a Clinic Admin or Doctor at a clinic the patient is associated with views that patient's record, **Then** the acceptance record (document, version, and timestamp) is visible to them, read-only.

---

### User Story 4 - Previously Complete Patients Are Re-Flagged When Requirements Change (Priority: P4)

As the clinic operator, when we introduce a new required field, a new consent document, or a new version of an existing consent document, I want previously-complete patients to be required to meet the new requirement before they can book again, so our records and consents always reflect what's currently required — without disrupting care they've already got scheduled.

**Why this priority**: This safeguards long-term data and compliance integrity, but it only matters once the system has been live long enough for requirements to change, making it the least urgent of the four stories.

**Independent Test**: Mark a test patient's profile fully complete, introduce a new required field or a new document version, confirm the patient is re-flagged incomplete and blocked from new scheduling, confirm their existing appointments are untouched, then complete the new requirement and confirm they become eligible again without redoing anything already on file.

**Acceptance Scenarios**:

1. **Given** a Patient's profile is fully complete, **When** a new field or section is added to the profile requirements, **Then** the system re-flags that patient's profile as incomplete.
2. **Given** a Patient's profile is fully complete, **When** the required version of a Section 5 document changes, or a new Section 5 document is added, **Then** the system re-flags that patient's profile as incomplete until the current version is accepted.
3. **Given** a Patient has been re-flagged incomplete under a changed requirement, **When** they log in, **Then** all of their previously entered section data is still present, and only the new or changed requirement remains to be completed.
4. **Given** a Patient has been re-flagged incomplete under a changed requirement, **When** the system re-evaluates their scheduling eligibility, **Then** their existing (already scheduled) appointments remain scheduled and unaffected — only their ability to schedule new appointments is blocked until they meet the new requirement.

---

### Edge Cases

- What happens when a Clinic Admin submits a brand-new patient email that turns out to already be in use by the time of submission (e.g., another admin onboarded the same person moments earlier)? The system must reject the creation and direct the admin back through the existing-patient path instead.
- What happens if a Patient closes their browser mid-section without explicitly saving? Only explicitly saved values are retained; unsaved in-progress entries are lost, consistent with how partial saves work elsewhere (Feature 011).
- What happens when a Patient's insurance has no Group Number? The patient can indicate it does not apply and still complete Section 3.
- What happens if a Patient tries to schedule an appointment while their profile is incomplete? The attempt is blocked with a clear explanation of why, consistent with FR-020.
- What happens to a Patient's existing appointments when they are re-flagged incomplete (User Story 4)? They are unaffected — only new scheduling is blocked, per FR-023.
- What happens when a Patient associated with multiple clinics completes their profile? Sections 2 through 5 are a single record shared across every clinic they're associated with, consistent with how the rest of a Patient's profile already works (Feature 011) — completing it once satisfies the requirement for every associated clinic.
- What happens if a Patient with an incomplete profile reaches the scheduling flow anyway (e.g. a stale bookmark or browser back-navigation), bypassing the disabled entry point on their home page (FR-025)? The attempt is still blocked per FR-020 — the disabled entry point is a proactive convenience, not the only enforcement.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The system MUST allow a Clinic Admin to begin onboarding a Patient by entering only that patient's email address, without requiring any other field up front.
- **FR-002**: When the entered email matches an existing Patient account, the system MUST display that patient's Section 1 information on file (first name, last name, date of birth, address, and Biological Sex/Personal Phone if already supplied by the patient) on screen together with the message "This patient already exists in the system, click Confirm to add this patient to this clinic," and MUST NOT require the Clinic Admin to re-enter any of it.
- **FR-003**: When the Clinic Admin confirms an existing-patient match (FR-002), the system MUST associate that existing Patient account with the Clinic Admin's clinic and MUST NOT create a duplicate Patient record, consistent with the existing cross-clinic patient linking rule (Feature 001, FR-007/FR-008).
- **FR-004**: When the Clinic Admin confirms an existing-patient match for a patient already associated with their own clinic, the system MUST inform the admin the patient is already part of this clinic and MUST NOT create a duplicate association.
- **FR-005**: When the entered email does not match any existing Patient account, the system MUST require the Clinic Admin to provide First Name, Last Name, Date of Birth, and Address before the new Patient account can be created; the system MUST NOT require Biological Sex or Personal Phone from the Clinic Admin at this step (see FR-007).
- **FR-006**: When the entered email matches an existing account that is not a Patient (Doctor, Clinic Admin, or System Admin), the system MUST reject the onboarding attempt and explain that the email belongs to a different type of account, consistent with existing cross-role email uniqueness (Feature 001, FR-009).
- **FR-007**: Biological Sex and Personal Phone are Patient-only fields: onboarding a Doctor or a Clinic Admin is unaffected by this feature. For a Patient, neither field is collected by the Clinic Admin at onboarding (FR-005); instead, the Patient MUST supply both themselves after logging in, as part of completing their own profile, and both count toward the fields required for the profile to be marked fully complete (FR-019).
- **FR-008**: Email, First Name, Last Name, Date of Birth, and Address remain the mandatory baseline fields captured for every user account the application creates (Clinic Admin, Doctor, Patient), consistent with the existing baseline (Feature 001, FR-017).
- **FR-009**: A newly created Patient account MUST start with its profile marked incomplete until Biological Sex, Personal Phone, and Sections 2 through 5 are all completed (see FR-019).
- **FR-010**: The system MUST allow a Patient to log in using an account created by a Clinic Admin regardless of whether their profile is complete or incomplete.
- **FR-011**: A Patient with an incomplete profile MUST be able to log in and access and complete Biological Sex, Personal Phone, and any of Sections 2 through 5, but MUST NOT be able to schedule an appointment until their profile is marked fully complete (FR-020).
- **FR-012**: The system MUST allow a Patient to save any of Sections 2 through 5 with only some of that section's fields completed, and to return later and finish it, without losing previously entered values.
- **FR-013**: Section 2 (Emergency Contact Information) MUST capture Contact Full Name, Relationship to Patient, and Primary Phone Number as required fields, and Secondary Phone Number as an optional field.
- **FR-014**: Section 3 (Insurance & Financial Responsibility) MUST capture Insurance Payer Name, Policy/Member ID, Policyholder Name, and Policyholder Relationship to Patient (Self, Spouse, or Child) as required fields; Group Number as required only when the patient's insurance plan issues one; and Policyholder Date of Birth and Policyholder Biological Sex/Gender as required fields that are pre-filled from the patient's own Section 1 information whenever Policyholder Relationship is "Self."
- **FR-015**: Section 4 (Clinical History & Health Intake) MUST capture: zero or more current medications (name, dosage, frequency — covering prescriptions, over-the-counter drugs, and supplements); zero or more known allergies and adverse reactions (category — medication, food, environmental, or latex — and severity — mild, moderate, or severe/anaphylaxis); a personal medical history (chronic conditions, past surgeries, prior hospitalizations); a family medical history; and a preferred pharmacy name. A Patient with no current medications or no known allergies MUST be able to explicitly indicate "none" for that part of the section rather than being blocked from completing it.
- **FR-016**: Section 5 (Legal Consents & Policy Acknowledgments) MUST require the Patient to view the full content of each currently required document — initially "Consent to Treat v1" and "Notice of Privacy Practices (NPP) v1" — before it can be accepted.
- **FR-017**: Upon a Patient accepting a Section 5 document, the system MUST create and permanently retain an immutable record of that acceptance, capturing: the specific document and version accepted, the exact date and time of acceptance (recorded in UTC), identifying information about the browser session used to accept it (network address and user agent), and a representation of the patient's signature (typed name or drawn signature). This record MUST never be edited or deleted once created.
- **FR-018**: The content of "Consent to Treat v1" and "Notice of Privacy Practices (NPP) v1" MUST use placeholder text for this feature; the actual legal text is out of scope and will be supplied by a future specification.
- **FR-019**: The system MUST mark a Patient's profile fully complete only once Biological Sex and Personal Phone (FR-007) are supplied, every required field in Sections 2 through 4 is filled in, and the currently required version of every Section 5 document has been accepted; it MUST mark the profile incomplete at any time this is not the case.
- **FR-020**: The system MUST prevent a Patient whose profile is not fully complete from scheduling an appointment, and MUST make the reason (incomplete profile) clear to the patient when they attempt to do so.
- **FR-021**: When a new field or section is added to the profile requirements, or when a Section 5 document's required version changes, or when a new Section 5 document is added, the system MUST re-evaluate every Patient's profile completeness against the new requirements and mark any previously-complete Patient whose profile no longer satisfies them as incomplete again.
- **FR-022**: A Patient re-marked incomplete under FR-021 MUST retain all of their previously entered section data; only the new or changed requirement needs to be completed to become fully complete again — the patient is not required to redo sections that already satisfy the current requirements.
- **FR-023**: Re-marking a Patient's profile incomplete (FR-021) MUST NOT cancel, modify, or otherwise affect that patient's existing (already scheduled) appointments; only the ability to schedule new appointments is affected.
- **FR-024**: The Patient's entire profile — Section 1 (Demographics & Contact Info, including Biological Sex and Personal Phone), Emergency Contact (Section 2), Insurance (Section 3), Clinical History (Section 4), and Legal Consent (Section 5) — MUST be visible to the patient themselves and to any Clinic Admin or Doctor at a clinic the patient is associated with, consistent with the existing clinic-scoped visibility already applied to a Patient's other information (Feature 001, FR-010). This feature does not grant any role the ability to edit this data on the patient's behalf — visibility is read-only for Clinic Admins and Doctors.
- **FR-025**: In addition to blocking the scheduling attempt itself (FR-020), the system MUST proactively surface an incomplete profile to the Patient in two places: the Patient's home page MUST display an indicator that their profile is incomplete together with a direct path to the page where they complete it, and the primary "Schedule appointment" entry point MUST be disabled — not merely rejected on submission — for as long as the profile remains incomplete.

### Key Entities

- **Patient Profile**: Extends the existing Patient User Account (Feature 001) with Biological Sex and Personal Phone in its Section 1 information — both supplied by the patient themselves after login, not by the Clinic Admin at creation — plus a Profile Completion Status. Sections 2 through 5 below are additional parts of this same profile.
- **Emergency Contact**: One per Patient — Contact Full Name, Relationship to Patient, Primary Phone Number, and an optional Secondary Phone Number.
- **Insurance & Financial Responsibility**: One per Patient — Insurance Payer Name, Policy/Member ID, an optional Group Number, Policyholder Name, Policyholder Relationship to Patient, Policyholder Date of Birth, and Policyholder Biological Sex/Gender.
- **Medication Entry**: Zero or more per Patient — Name, Dosage, Frequency.
- **Allergy/Adverse Reaction Entry**: Zero or more per Patient — Category, Description, Severity.
- **Clinical History Summary**: One per Patient — Personal Medical History narrative, Family Medical History narrative, Preferred Pharmacy Name.
- **Legal Consent Record**: One per Patient per accepted document version, immutable — document name and version, acceptance timestamp, session-identifying information, and signature representation. Never updated or removed once created.
- **Profile Completion Status**: Derived per Patient — Complete or Incomplete, computed from every required Section 1-4 field and every currently required Section 5 document version; recalculated whenever the underlying requirements or the patient's data change.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: A Clinic Admin can onboard a patient who already exists in the system to their clinic using only the patient's email address, in under 30 seconds.
- **SC-002**: A Clinic Admin can onboard a brand-new patient in under 2 minutes (consistent with the existing onboarding timing target, Feature 001 SC-002), since the fields they must enter are unchanged from today.
- **SC-003**: 100% of newly onboarded patients are unable to schedule an appointment until every required section and every current consent document is complete.
- **SC-004**: A patient can save partial progress in any section, log out, log back in, and resume with 100% of their previously entered values intact.
- **SC-005**: 100% of legal consent acceptances produce a permanent record containing the document/version, timestamp, session-identifying information, and signature.
- **SC-006**: When a new profile requirement is introduced, 100% of previously-complete patients affected by it are correctly re-flagged incomplete, while 0% of their existing appointments are altered or cancelled.
- **SC-007**: 100% of attempts to onboard a patient using an email already registered to a non-Patient account are rejected with a clear, actionable message.

## Assumptions

- Biological Sex is captured as a selectable value (e.g., Male, Female, Intersex, Prefer not to say) rather than free text, and the same value set is reused for the Section 3 Policyholder Biological Sex/Gender field.
- Relationship to Patient (Section 2) is offered as a selectable list matching the examples given (Spousal, Parent, Sibling, Friend, Guardian) plus an "Other" free-text option.
- Personal Medical History and Family Medical History are captured as free-text narrative fields rather than structured repeatable lists, consistent with how they were described.
- Preferred Pharmacy Name is a single free-text field; no pharmacy directory or lookup is in scope.
- The auto-fill of Policyholder Date of Birth and Biological Sex/Gender when Policyholder Relationship is "Self" copies the patient's own values at the time Section 3 is completed; it is not a live link that updates automatically if the patient later edits their own information.
- A Patient's Sections 2 through 5 data is a single record shared across every clinic the patient is associated with, not duplicated per clinic — consistent with the existing precedent that a Patient's profile is one shared record everywhere they're linked (Feature 011).
- Sections 2 through 5 can be completed in any order and saved independently; there is no required sequence a patient must follow.
- Existing patients onboarded before this feature ships do not have Biological Sex or Personal Phone on file. The same rule that re-flags a patient incomplete when new requirements are introduced (FR-021) applies to them: they are marked incomplete and must supply these two fields, along with completing Sections 2 through 5, before they can schedule appointments. No existing appointment is affected by this transition.
- Group Number (Section 3) is required only when the patient's insurance plan issues one; the patient can indicate it does not apply and still complete the section.
- The actual legal text of "Consent to Treat" and the "Notice of Privacy Practices" is out of scope for this feature (FR-018); only the acceptance mechanism and immutable audit record are in scope.
