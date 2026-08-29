# Feature Specification: Doctor Professional Details

**Feature Branch**: `023-doctor-professional-details`

**Created**: 2026-08-25

**Status**: Draft

**Input**: User description: "Add 3 fields to doctor details Professional Bio, NPI Number, State License Number"

## User Scenarios & Testing *(mandatory)*

### User Story 1 - A Doctor documents their own professional credentials (Priority: P1)

A Doctor opens their Edit Profile page and adds a short professional biography, their National
Provider Identifier (NPI) number, and their state medical license number — the same way they
already add their specialty today. They can leave any or all of these blank, save just one of
them at a time, and come back later to fill in the rest without affecting anything else already
saved on their profile.

**Why this priority**: This is the whole feature's foundation — without a place to enter this
information, nothing else in this feature can happen. It delivers value on its own: a Doctor who
wants to record this information can now do so, matching how Specialty already works.

**Independent Test**: Log in as a Doctor, open Edit Profile, enter a Professional Bio, NPI Number,
and State License Number, save, reload the page, and confirm all three read back correctly. Save
just one of the three again and confirm the other two, plus every other already-saved section of
the profile (Basic Information, Specialty), are unaffected.

**Acceptance Scenarios**:

1. **Given** a Doctor with none of these three fields set, **When** they open Edit Profile,
   **Then** all three fields appear, empty, alongside their existing Specialty field.
2. **Given** a Doctor filling in all three fields with valid values, **When** they save,
   **Then** the save succeeds and reloading the page shows the same three values.
3. **Given** a Doctor who has already saved a Professional Bio and State License Number,
   **When** they update only their NPI Number and save, **Then** the Professional Bio and State
   License Number remain exactly what they were before.
4. **Given** a Doctor entering an NPI Number that is not exactly 10 digits, **When** they attempt
   to save, **Then** the save is rejected with a message explaining the required format, and
   nothing is persisted.
5. **Given** a Doctor who leaves all three fields blank, **When** they use every other part of the
   application (logging in, being booked for appointments, viewing their schedule), **Then**
   nothing is degraded or blocked as a result.

---

### Edge Cases

- What happens when a Doctor enters an NPI Number that isn't exactly 10 numeric digits (too
  short, too long, or contains non-digit characters)? The save is rejected with a clear
  validation message; the previously-saved value (if any) is unchanged.
- What happens when a Doctor leaves all three fields blank forever? Nothing else in the
  application is affected — these fields carry no completeness requirement (FR-003).
- What happens when two different Doctors happen to enter the same NPI Number (e.g., a typo)?
  The system does not block this — see Assumptions.
- What happens when a Doctor pastes a very long Professional Bio? The save is rejected once it
  exceeds the maximum length (FR-006), with a clear validation message.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: System MUST allow a Doctor to view their own Professional Bio, NPI Number, and
  State License Number on their own Edit Profile page.
- **FR-002**: System MUST allow a Doctor to add or update their own Professional Bio, NPI Number,
  and State License Number at any time, independent of every other part of their profile
  (Basic Information, Specialty) — saving one MUST NOT alter or require re-entering the others.
- **FR-003**: All three fields MUST be optional. A Doctor account with any or all of them blank
  MUST retain full, unrestricted use of every existing capability (login, scheduling, receiving
  appointments).
- **FR-004**: Doctor onboarding (account creation performed by a Clinic Admin or System Admin)
  MUST NOT collect or require any of these three fields — they are supplied later, by the Doctor
  themselves, the same way Specialty's value can be revised later even though it happens to also
  be collected at onboarding time today.
- **FR-005**: System MUST reject a save of NPI Number unless it is exactly 10 numeric digits.
- **FR-006**: System MUST reject a save of Professional Bio longer than 2000 characters.
- **FR-007**: System MUST reject a save of State License Number longer than 50 characters.
- **FR-008**: System MUST NOT require Professional Bio, NPI Number, or State License Number to be
  unique across Doctor accounts.
- **FR-009**: Professional Bio, NPI Number, and State License Number MUST be visible only to the
  Doctor themselves, via their own Edit Profile page. System MUST NOT expose any of the three to
  Patients (e.g., when choosing a doctor to book with) or to Clinic Admins (e.g., on a doctor
  roster/list) in this version.

### Key Entities *(include if feature involves data)*

- **Doctor Details**: The existing per-Doctor record that already holds Specialty (introduced in
  022-role-details-endpoints) gains three new, independently-optional attributes: Professional
  Bio (free-text, up to 2000 characters), NPI Number (exactly 10 numeric digits when present),
  and State License Number (free-text, up to 50 characters, since license number formats vary by
  U.S. state and no single format applies universally).

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: A Doctor can enter and save all three new fields, starting from their own Edit
  Profile page, in under 1 minute.
- **SC-002**: 100% of NPI Numbers accepted by the system are exactly 10 numeric digits — no
  malformed value is ever persisted.
- **SC-003**: Every existing Doctor account continues to function with zero disruption
  (login, scheduling, appointments) while all three new fields remain blank.
- **SC-004**: Saving any one of the three fields never alters the previously-saved value of the
  other two, or of any other already-saved profile information (Specialty, Basic Information).

## Assumptions

- **NPI format**: The National Provider Identifier is a nationally standardized 10-digit number
  (per the U.S. Centers for Medicare & Medicaid Services' NPPES registry), so "exactly 10 numeric
  digits" is used as the validation rule (FR-005) rather than treated as an open clarification.
  This feature validates only the format, not that the number is real or currently active in the
  NPPES registry — no external registry lookup/integration is in scope.
- **State License Number format**: Unlike NPI, license number formats vary by issuing state with
  no single universal pattern, so this field is stored as free text with only a generous maximum
  length (FR-007), not a specific pattern.
- **No uniqueness enforcement**: Neither NPI Number nor State License Number is enforced as unique
  across Doctor accounts in this version (FR-008) — matching how Specialty itself carries no
  uniqueness constraint today. Preventing duplicate/fraudulent entries would require verifying
  against an authoritative external registry, which is out of scope here.
- **Not collected at onboarding**: These three fields are treated the same way Personal Phone
  (Patient) already is — supplied later by the account holder via their own Edit Profile, not
  collected by whoever onboards the account. This keeps onboarding forms unchanged.
- **No completeness gating**: Unlike a Patient's profile, a Doctor's profile has no
  "incomplete/complete" concept today (research.md #4, 022-role-details-endpoints — a Doctor's
  `profileComplete` is unconditionally true). This feature does not introduce one; leaving all
  three fields blank forever has no consequence anywhere else in the application.
- **Self-service-only visibility (clarified)**: Asked where these three fields should be visible
  beyond the Doctor's own Edit Profile page — options ranged from self-service-only up to also
  surfacing Professional Bio to Patients (mirroring Specialty's existing patient-facing visibility
  in `DoctorSummaryResponse`) and NPI/License to Clinic Admins for credential verification. The
  answer was self-service-only (FR-009): smallest, safest v1 scope: nothing beyond the Doctor's
  own Edit Profile page changes. Broader visibility (e.g., a patient-facing bio, or Clinic-Admin
  credential verification) was explicitly deferred to a future feature, not ruled out.
