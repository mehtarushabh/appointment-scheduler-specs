# Feature Specification: Role Details Endpoints

**Feature Branch**: `022-role-details-endpoints`

**Created**: 2026-08-24

**Status**: Draft

**Input**: User description: a set of backend restructuring decisions reached in conversation
(not a single freeform request), continuing directly from feature 021: (1) give every role's own
extra detail (a Doctor's specialty, a Patient's personal phone, and — for now, empty — a Clinic
Admin's and a System Admin's own future fields) its own dedicated, independently-saved
endpoint, matching the pattern feature 021 already established for a Patient's insurance/emergency
contact/clinical history/consents; (2) narrow `GET /me/profile` to only the fields needed to
operate the application (adding a profile-completeness flag, removing personal phone and
specialty) and move it into `UserInfoController` alongside `GET /me`, fetched once per session and
reused everywhere, so the app shell no longer fetches a Patient's entire detail record just to read
one boolean; (3) move `biologicalSex` off the Patient-only detail record onto the shared `users`
account fields, since it is common to every role, and collect it when a Clinic Admin or Doctor
account is created — the same way name/date of birth/address already are — while a Patient
continues to supply it themselves later, unchanged.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - A Doctor's specialty and a Patient's personal phone each save on their own (Priority: P1) 🎯 MVP

As a Doctor, when I open Edit Profile I want to update my specialty without it being bundled into
the same save as my name and address, and as a Patient I want my personal phone to live and save
alongside my other Patient-only details (insurance, emergency contact, etc.) instead of inside
Basic Information — so that saving one piece of information never requires re-submitting fields I
didn't change, matching how every other Patient detail section already works.

**Why this priority**: This is the foundation everything else in this feature depends on — Basic
Information's response can't be narrowed (User Story 2) until specialty and personal phone have
somewhere else to live and be edited.

**Independent Test**: As a Doctor, open Edit Profile, confirm Specialty is its own section with its
own save action, edit and save it, and confirm Basic Information (name/date of birth/address) is
unaffected. As a Patient, confirm Personal Phone now appears and saves independently of Basic
Information, with every other already-saved section untouched.

**Acceptance Scenarios**:

1. **Given** a Doctor with an existing specialty, **When** they open Edit Profile, **Then** they see
   their current specialty in its own section, separate from the Basic Information form.
2. **Given** that Doctor, **When** they change and save only their specialty, **Then** the save
   succeeds without requiring or resubmitting their name, date of birth, or address.
3. **Given** a Patient with insurance and emergency contact already saved, **When** they open Edit
   Profile, **Then** their personal phone reads back correctly from wherever it now lives, and
   saving it does not alter their already-saved insurance or emergency contact values (the same
   no-clobber guarantee feature 021 established for the other sections).
4. **Given** a Clinic Admin or System Admin, **When** they open Edit Profile today, **Then** nothing
   changes for them yet — this story establishes the same pattern for their roles but leaves it
   empty until a real field exists (see Assumptions).

---

### User Story 2 - The app stops fetching a Patient's full detail record just to check one flag (Priority: P2)

As a developer maintaining this codebase, I want the response that already carries every role's
shared Basic Information to also carry a profile-completeness flag, fetched once per session and
reused everywhere it's needed, so that logging in as a Patient no longer triggers a full fetch of
their insurance, emergency contact, clinical history, and consents (all necessary today) — merely
to grey out one navigation link when their profile isn't complete yet.

**Why this priority**: A real efficiency and clarity win, but it depends on User Story 1 already
giving specialty and personal phone somewhere else to live — Basic Information's response can't
narrow until then.

**Independent Test**: Log in as a Patient whose profile is incomplete; confirm the navigation link
that requires a complete profile is still correctly disabled, while confirming (via the network
requests made) that the full Patient-detail endpoint is no longer called until the Patient actually
opens Edit Profile.

**Acceptance Scenarios**:

1. **Given** a Patient with an incomplete profile, **When** they log in, **Then** the navigation
   link gated on profile completeness is still disabled, exactly as before this feature.
2. **Given** that same Patient, **When** they open Edit Profile, **Then** Basic Information
   (name/email/date of birth/address/biological sex) still displays correctly, sourced from data
   already fetched at login rather than fetched again.
3. **Given** any role, **When** they open Edit Profile, **Then** neither their specialty/personal
   phone/insurance/etc. (User Story 1's endpoints) nor anything else appears in the response that
   also carries their shared Basic Information — that response now contains only what the
   application needs to operate, independent of which page is showing.

---

### User Story 3 - Biological sex is collected the same way for every role, not just Patients (Priority: P3)

As a Clinic Admin onboarding a new Doctor, or creating another Clinic Admin for my clinic, I want to
record that person's biological sex at the same time I record their name and date of birth, so that
this information doesn't have to wait for the Doctor or Clinic Admin to supply it themselves later
through some other screen that doesn't exist today.

**Why this priority**: The smallest, most self-contained piece of this feature — genuinely new
capability, but independent of whether User Stories 1 and 2 have shipped, and lowest urgency of the
three.

**Independent Test**: As a Clinic Admin, onboard a new Doctor and confirm the onboarding form
includes and requires a Biological Sex field; confirm the created Doctor's account has that value
saved and it displays correctly on the Doctor's own Basic Information. Confirm a newly onboarded
Patient's account is completely unaffected — no Biological Sex field appears on that flow.

**Acceptance Scenarios**:

1. **Given** a Clinic Admin onboarding a new Doctor, **When** they fill out the onboarding form,
   **Then** Biological Sex is a required field alongside name, date of birth, and address.
2. **Given** a Clinic Admin creating another Clinic Admin for their own clinic (or a System Admin
   registering a new clinic with its first Clinic Admin), **When** they fill out that form, **Then**
   Biological Sex is likewise required.
3. **Given** a Clinic Admin onboarding a new Patient, **When** they fill out that form, **Then**
   Biological Sex does not appear — a Patient continues to supply it themselves later, unchanged.
4. **Given** any role whose account now has a biological sex on file, **When** they open their own
   Edit Profile, **Then** they can view and change it there, the same way they already can for their
   name, date of birth, and address.

---

### Edge Cases

- What happens to a Doctor's already-saved specialty and a Patient's already-saved personal phone
  during this restructuring? Both must read back identically through their new endpoints — this
  restructuring MUST NOT be the reason either value is lost or blanked.
- What happens to a Patient's already-saved insurance, emergency contact, or clinical history when
  personal phone joins that same underlying record? Nothing — the no-clobber discipline feature 021
  established (find-or-create the one record, mutate only the section being saved) applies equally
  to this new field.
- What happens for a Doctor, Clinic Admin, or System Admin account created *before* this feature
  ships, which has no biological sex on file? It reads back as not-yet-supplied (not a default
  value), exactly like a pre-existing Patient's biological sex does today before they supply it —
  they can supply it later via their own Basic Information section.
- What happens if a Clinic Admin or System Admin opens Edit Profile after this feature ships, given
  neither has any field on their own detail endpoint yet? The endpoint exists and returns
  successfully; there is simply nothing new to show beyond today's Basic Information.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: A Doctor's specialty MUST be readable and editable through its own endpoint,
  independent of the shared Basic Information endpoint, saved on its own without requiring any
  other field to be resubmitted.
- **FR-002**: A Patient's personal phone MUST move off the shared Basic Information endpoint onto
  the same consolidated Patient-detail record as insurance/emergency contact/clinical history
  (feature 021), readable and editable through its own independently-saved section there.
- **FR-003**: A Clinic Admin and a System Admin MUST each have their own dedicated detail-read
  endpoint, structured identically in kind to a Doctor's and a Patient's, even though neither
  currently has a field to return.
- **FR-004**: None of the four role-specific detail endpoints (Patient, Doctor, Clinic Admin,
  System Admin) may be fetched for any user other than the caller's own account, nor for a role
  other than the caller's own.
- **FR-005**: None of the role-specific detail endpoints may be fetched automatically at login or
  on every page — each is fetched only when that role's own user opens the screen where that
  data is actually shown or edited.
- **FR-006**: The response already carrying every role's shared Basic Information (name, email,
  date of birth, address, biological sex) MUST also carry a profile-completeness indicator, and
  MUST NOT carry specialty, personal phone, or any other role-specific detail field.
- **FR-007**: The endpoint serving Basic Information MUST be served by the same controller that
  serves the current user's own display-name/session endpoint, since both describe "the current
  user," not "how to edit one section."
- **FR-008**: The application MUST fetch Basic Information once per session, immediately alongside
  the existing session/display-name fetch, and reuse that result everywhere it is needed rather
  than re-fetching it per page.
- **FR-009**: Any part of the application that needs only to know whether a Patient's profile is
  complete MUST read that from the once-per-session Basic Information fetch (FR-008), never by
  fetching the Patient's full detail record.
- **FR-010**: Biological sex MUST be stored as a field common to every role's account, not specific
  to Patients.
- **FR-011**: Creating a new Doctor account, and creating a new Clinic Admin account (whether by an
  existing Clinic Admin for their own clinic, or as part of registering a new clinic), MUST require
  biological sex the same way name, date of birth, and address already are required.
- **FR-012**: Creating a new Patient account MUST NOT collect biological sex — unchanged from
  before this feature, it continues to be supplied by the Patient themselves later.
- **FR-013**: Every role MUST be able to view and edit their own biological sex through the same
  Basic Information section used for their other shared fields, regardless of whether it was
  supplied at account creation.
- **FR-014**: This restructuring MUST NOT lose, blank, or misattribute any already-saved specialty
  or personal phone value — every previously-saved value MUST read back identically through its
  new endpoint after the change.

### Key Entities

- **User**: every role's shared account fields. Regains `biologicalSex` (moved here from the
  Patient Detail Record introduced in feature 021), since it now applies to every role.
- **Patient Detail Record** *(existing, from feature 021)*: gains `personalPhone` (moved here from
  User, where feature 021 had left it as a Patient-only exception).
- **Doctor Detail Record** *(existing, from feature 011)*: unchanged in storage — already holds
  `specialty`. Only its exposure changes: read/written through its own endpoint instead of nested
  inside the shared Basic Information response.
- **Clinic Admin Detail Record**, **System Admin Detail Record** *(new endpoints, no new storage
  yet)*: each returns a fixed, empty shape today — establishing where a future field for that role
  would live, without creating a table that has nothing to store.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: A Patient's login no longer triggers a fetch of their full insurance/emergency
  contact/clinical history/consents — only a fetch of the same shared Basic Information response
  every other role also gets, measurably smaller than what today's login-time fetch retrieves.
- **SC-002**: 100% of a sample of Doctors' previously-saved specialty and Patients' previously-saved
  personal phone values read back identical to their pre-change values after this feature ships.
- **SC-003**: 100% of existing automated test coverage for every screen and endpoint this feature
  touches continues to pass unmodified in what it asserts (only internal names/paths may change in
  how a test reaches an assertion, never the assertion itself).
- **SC-004**: A Clinic Admin onboarding a new Doctor, or a new Clinic Admin, cannot submit that
  onboarding form without supplying biological sex — the same way they already cannot without
  supplying name and date of birth.
- **SC-005**: A developer unfamiliar with this codebase can correctly guess what each of
  `UserInfoController`'s, `DoctorDetailsController`'s, `ClinicAdminDetailsController`'s,
  `SystemAdminDetailsController`'s, and `PatientDetailsController`'s endpoints return from their
  names alone.

## Assumptions

- Write (PATCH) endpoints for Clinic Admin's and System Admin's own detail records are explicitly
  out of scope for this feature — there is nothing yet to edit for either role. Their read
  endpoints exist now so the pattern is established uniformly across all four roles; a write
  endpoint for either follows later, whenever a real field for that role exists (matching feature
  021's own precedent for why an empty Clinic Admin table was excluded from that feature).
- Clinic Admin's and System Admin's detail endpoints are not backed by any new database table today
  — they return a fixed, empty response computed in code, not persisted data. A table is only
  introduced when the first real field for that role is added.
- "Creating a new Clinic Admin account" includes both paths that exist today: a System Admin
  registering a brand-new clinic (which creates that clinic's first Clinic Admin as part of the
  same request) and an existing Clinic Admin onboarding an additional Clinic Admin for their own
  clinic. Both require biological sex under FR-011.
- Biological sex remains optional to supply at the moment of account creation is explicitly not the
  chosen design — FR-011 requires it, matching how name/date of birth/address are already required
  today for these same onboarding flows, not treated as a new special case.
- This restructuring is a single, atomic rollout — the old and new response shapes are not expected
  to coexist in production at once, consistent with how feature 021 and every prior feature in this
  project have shipped.
