# Feature Specification: User Data Restructuring

**Feature Branch**: `021-user-data-restructuring`

**Created**: 2026-08-24

**Status**: Draft

**Input**: User description: a set of backend restructuring decisions reached in conversation
(not a single freeform request): (2) consolidate a Patient's insurance, emergency contact, and
clinical-history-summary records into one `patient_details` table with ordinary typed columns
(not JSON — that idea was raised and rejected during the conversation for the list-shaped and
append-only data), matching the table-per-role pattern this codebase already uses for Doctors
(`doctor_details`), and move `biologicalSex`/`personalPhone` off the `users` table onto it, so
`users` holds only the fields common to every role; (3) replace the two heaviest list/summary
endpoints' response shape with small, purpose-built types (no email/date of birth/address/etc. in
a row-listing response) instead of reusing the full `UserResponse`; (4) rename `MeController` to
`UserInfoController`, and split the parts of `ProfileController`/`MyProfileResponse` that are
actually Patient-only into their own `PatientDetailsController`/`PatientDetailsResponse`, leaving
`ProfileController` covering only what it now accurately describes — every role's own basic
info. A fourth idea raised in conversation (merging `/me/appointments/search` and
`/clinics/me/appointments/search`) was evaluated and rejected — it is not part of this feature.

## Clarifications

### Session 2026-08-24

- Q: Should `biologicalSex`/`personalPhone` moving to the new `patient_details` table also move
  where they appear in the API (e.g., off the "basic information" response, onto the new
  Patient-details response), since that's their new storage location? → A: No — moving their
  storage location must not change what a user sees or how the frontend is organized. They
  continue to read/write through the same "basic information" endpoint they do today (FR-013),
  exactly matching the precedent this codebase already established for a Doctor's specialty
  (stored in its own `doctor_details` table since feature 011, but still read through
  `User.getSpecialty()` transparently). Only their storage location changes.

## User Scenarios & Testing *(mandatory)*

<!--
  This feature has no new end-user-facing behavior — it is an internal data-model and API-shape
  restructuring, reached through direct conversation with the person requesting it rather than a
  description of an external user's problem. Its "users" are therefore this codebase's own
  maintainers (present-day and future), for whom the current shape is itself the problem: a
  `users` table carrying fields that only apply to one role, three separate one-row-per-patient
  tables that could be one, and response/controller names that no longer describe what they
  return. Every story below must additionally guarantee zero change to what any actual application
  user sees or experiences — that guarantee is what makes this safe to ship as "no new feature."
-->

### User Story 1 - Every role's own data lives in its own table (Priority: P1) 🎯 MVP

As a developer maintaining this codebase, I want the `users` table to hold only the fields every
role shares, with each role's own additional details in that role's own table, so that adding or
changing one role's fields never touches a table three other roles also depend on, and so a
Patient's insurance, emergency contact, and clinical-history-summary information — three separate
records today — is one record, matching the table-per-role pattern already established for a
Doctor's specialty.

**Why this priority**: Every other story in this feature depends on this one — the response-shape
and controller-naming changes only make sense once the data they describe actually lives where its
new name/shape implies.

**Independent Test**: For an existing Patient who has already saved insurance, emergency contact,
and clinical-history information (and, separately, their biological sex/personal phone), confirm
every one of those values is still readable, still editable, and still exactly what it was before
this change — through the same screens, with nothing about the Edit Profile page's layout,
sections, or fields any different than before.

**Acceptance Scenarios**:

1. **Given** a Patient who saved insurance, emergency contact, and clinical-history information
   before this change, **When** they open Edit Profile after this change, **Then** every one of
   those values still displays exactly as they left it.
2. **Given** that same Patient, **When** they edit and save any one of those sections, **Then** the
   save succeeds exactly as it does today, and the other sections' values are unaffected.
3. **Given** a Patient who has saved their biological sex and personal phone, **When** they open
   Edit Profile, **Then** those two values still display under "Basic Information," in the same
   place they appear today — not moved to a different section.
4. **Given** a Doctor, Clinic Admin, or System Admin, **When** any of their own account data is
   read or edited anywhere in the application, **Then** nothing about what they see or can do is
   different from before this change — this story only touches Patient-specific tables and two
   Patient-only fields that were misplaced on the shared `users` table.

---

### User Story 2 - A list of users shows only what a row needs (Priority: P2)

As a developer maintaining this codebase, I want an endpoint that returns a list of doctors or
patients for a table/row display to return only the fields that row actually shows, so that a
screen listing dozens of people doesn't fetch (and doesn't risk ever accidentally displaying)
each person's email, date of birth, home address, or other detail the list was never going to show
— matching this codebase's own existing, deliberately-minimal precedent for one such list that
already gets this right.

**Why this priority**: A real but secondary cleanup once User Story 1 has simplified what the
detailed record even looks like — this story's own risk and value are independent of it, so it's
appropriately a P2, not bundled into the P1.

**Independent Test**: Compare a doctor-listing and a patient-listing screen's actual network
response, before and after this change — confirm the "after" response contains only identifying,
row-relevant fields, that every screen using that list still displays correctly, and that opening
an individual doctor's or patient's own detail view (a separate, existing screen) still shows
everything it does today.

**Acceptance Scenarios**:

1. **Given** a Clinic Admin viewing their clinic's Doctors list, **When** the list loads, **Then**
   the underlying response contains only each doctor's identifying and row-displayed fields — not
   their email, date of birth, or address.
2. **Given** a Clinic Admin or Doctor viewing the clinic's Patients list, **When** the list loads,
   **Then** the underlying response contains only each patient's identifying and row-displayed
   fields, in the same minimal shape as the Doctors list above.
3. **Given** any of the screens that already correctly use a minimal list response today (e.g., a
   Patient's own Doctor filter on the Appointments page), **When** this change ships, **Then**
   nothing about that existing screen's behavior or response shape changes.
4. **Given** a user clicks into an individual doctor's or patient's own detail view from any list,
   **When** that detail view loads, **Then** it still shows everything it shows today — this story
   only narrows the *list* response, never the detail view.

---

### User Story 3 - Every controller and response type is named for what it actually returns (Priority: P3)

As a developer maintaining this codebase, I want a Patient's own genuinely Patient-only data
(insurance, emergency contact, clinical history, consent records) served from its own,
accurately-named controller and response type — separate from the controller and response type
that serve every role's shared "basic information" — and the small "who's currently logged in"
endpoint named for what it is, so that a future contributor can tell what each one returns without
reading its implementation.

**Why this priority**: Pure naming/organization clarity with zero functional risk — valuable, but
appropriately last since nothing else depends on it and it carries the least urgency.

**Independent Test**: Confirm every screen that reads or writes basic information, or Patient-only
detail information, still works exactly as before — only the internal names of the endpoints and
response types backing them have changed, confirmed by comparing before/after behavior on the Edit
Profile page.

**Acceptance Scenarios**:

1. **Given** the endpoint that returns the current user's own display name and clinic name (used
   to render the app's own navigation header), **When** this change ships, **Then** it still
   returns exactly the same data, from a controller now named for what it does.
2. **Given** any role's Edit Profile "Basic Information" section, **When** it is read or saved,
   **Then** it behaves exactly as before, still served by the controller responsible for every
   role's shared basic information — not renamed to imply it is Patient-only, since it is not.
3. **Given** a Patient's insurance, emergency contact, clinical history, and consent sections,
   **When** any of them is read or saved, **Then** each behaves exactly as before, now served by a
   controller and response type both named for the fact that they are genuinely Patient-only.

---

### Edge Cases

- What happens to a Patient's already-saved insurance, emergency contact, or clinical-history data
  during this restructuring? It must all still exist, attached to the same Patient, in the
  consolidated record — this restructuring MUST NOT be the reason any previously-saved value is
  lost, blanked, or attached to the wrong person.
- What happens to a Patient who has saved some of these sections but not others (e.g., insurance
  saved, clinical history never touched)? The consolidated record reflects exactly that same
  partial state — a section that was never saved before this change still shows as not-yet-saved
  afterward, not as newly blank data that looks like it was cleared.
- What happens to a Doctor's or Clinic Admin's own data during this restructuring? Nothing —
  User Story 1 touches only Patient-specific tables and fields; every other role's data is
  completely unaffected by it.
- What happens if two different features, one built against the old list-response shape and one
  against the new one, are ever in play at once during a rollout? Out of scope for this
  specification — a single, atomic rollout (old shape fully replaced by new) is assumed, consistent
  with how every other feature in this project has shipped so far.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The `users` table (or whatever backs it) MUST hold only the fields common to every
  role (name, email, date of birth, address, and the account-level fields every role already
  shares) — no field that applies to only one role.
- **FR-002**: A Patient's insurance information, emergency contact information, and
  clinical-history-summary information (the narrative/summary fields, not the separate lists of
  individual medications or allergies — see FR-005) MUST be stored as one consolidated
  Patient-detail record per Patient, not three separate records.
- **FR-003**: A Patient's biological sex and personal phone MUST move off the shared `users`
  record onto the same consolidated Patient-detail record as FR-002.
- **FR-004**: The consolidated Patient-detail record's fields MUST be ordinary, individually typed
  and validated fields — not a single unstructured blob — so each field keeps the same data-typing
  and validation guarantees it has today.
- **FR-005**: A Patient's individual medications, individual allergies, and consent-acceptance
  history MUST remain their own separate records (one entry per medication, per allergy, per
  consent acceptance) — FR-002's consolidation applies only to the one-record-per-Patient
  insurance/emergency-contact/clinical-history-summary data, never to these inherently
  multi-record lists or to the consent history's append-only record of what was accepted and when.
- **FR-006**: This restructuring MUST NOT lose, blank, or misattribute any Patient's
  already-saved insurance, emergency contact, clinical-history-summary, biological sex, or
  personal phone data — every previously-saved value MUST read back identically after the change.
- **FR-007**: A list-of-doctors response and a list-of-patients response (the two used to render a
  Doctors table and a Patients table anywhere in the application) MUST each return only
  identifying and row-displayed fields — not email, date of birth, address, or any other field
  the row itself doesn't show.
- **FR-008**: An individual doctor's or patient's own detail view (reached by selecting them from
  a list) MUST continue to show everything it shows today — FR-007 narrows only the list response,
  never the detail view.
- **FR-009**: The endpoint currently returning the logged-in user's own display name and clinic
  name (used for the application's own navigation header) MUST continue returning exactly that
  same data, unaffected by every other requirement in this feature — the requirement here is
  purely that its serving controller is now named for what it does.
- **FR-010**: The endpoint(s) and response type(s) covering a Patient's insurance, emergency
  contact, clinical history, and consent records MUST be served from a controller and response
  type both distinctly named for the fact that this data is Patient-only.
- **FR-011**: The endpoint and response type covering every role's own shared "basic information"
  (name, email, date of birth, address, and — where applicable — a Doctor's specialty) MUST remain
  served from a controller and response type that do not imply the data is specific to any one
  role, since it is not.
- **FR-012**: Every role's Edit Profile "Basic Information" section — including, for a Patient,
  biological sex and personal phone — MUST continue to be read and saved through the endpoint
  described in FR-011, regardless of where FR-003 relocates the underlying storage (Clarifications
  session 2026-08-24).
- **FR-013**: No screen's visible layout, field grouping, or behavior may change as a result of
  this feature — every requirement above is a change to internal data storage, response shape, or
  naming only.

### Key Entities

- **User**: an account of any role (System Admin, Clinic Admin, Doctor, Patient). After this
  feature, holds only the fields shared by every role.
- **Patient Detail Record** *(new, consolidates three existing records)*: one per Patient —
  insurance information, emergency contact information, clinical-history-summary information,
  biological sex, and personal phone. Replaces today's three separate one-per-Patient records
  (insurance, emergency contact, clinical-history-summary) plus the two fields FR-003 moves off
  User. Does not include a Patient's individual medications, individual allergies, or consent
  history (FR-005) — those remain their own multi-record entities, unchanged by this feature.
- **Doctor Detail Record**: unchanged by this feature — already exists today as its own
  per-Doctor record (specialty), the precedent this feature's Patient Detail Record follows.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: 100% of a sample of existing Patients' previously-saved insurance, emergency
  contact, clinical-history, biological-sex, and personal-phone values read back identical to
  their pre-change values after this feature ships.
- **SC-002**: 100% of existing automated test coverage for every screen and endpoint this feature
  touches continues to pass unmodified in what it asserts (only internal names/paths may change in
  how a test reaches an assertion, never the assertion itself) — codifying FR-013's "nothing
  visible changes" guarantee.
- **SC-003**: A doctor-listing or patient-listing response's payload size is measurably smaller
  after this change (fewer fields per row) with no loss of any field the corresponding screen
  actually renders.
- **SC-004**: A developer unfamiliar with this codebase can correctly guess what
  `UserInfoController`, `ProfileController`, and `PatientDetailsController` each return from their
  names alone, without opening any of them.

## Assumptions

- A Clinic Admin's own detail record is explicitly out of scope for this feature — there are no
  Clinic-Admin-specific fields today, and creating an empty table for a role with nothing yet to
  store in it would be speculative; the Doctor Detail Record precedent this feature follows for
  Patients demonstrates the same table-per-role pattern extends cleanly to Clinic Admin whenever a
  real field for it exists.
- Merging `POST /me/appointments/search` and `POST /clinics/me/appointments/search` was evaluated
  in the same conversation that produced this feature and explicitly rejected — they scope to
  different, non-overlapping data (one caller's own appointments vs. an entire clinic's), and
  merging them would mean branching authorization by caller role inside one endpoint, which this
  project's constitution (Principle II) already prohibits. Not part of this feature.
- This restructuring is a single, atomic rollout — the old and new data/response shapes are not
  expected to coexist in production at once.
- "Every existing automated test keeps passing" (SC-002) is the mechanism by which this feature's
  core promise — nothing user-visible changes — is actually verified, not merely asserted.
