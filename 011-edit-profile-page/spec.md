# Feature Specification: Edit Profile Page

**Feature Branch**: `011-edit-profile-page`

**Created**: 2026-08-22

**Status**: Draft

**Input**: User description: "The spec is to implement the edit profile page. When the user clicks edit profile from the dropdown, the user will be taken to the edit profile page. User can edit it's own information. applicable to all user types. Follow the same style guidelines."

## Clarifications

### Session 2026-08-22

- Q: Should this feature's underlying design take concrete steps now to make adding future per-role fields (like insurance info) easy later, or should it stay scoped to today's fixed field list with extensibility deferred? → A: Build an explicit extensibility mechanism now (Option A) — the data model and API contract must be structured so new per-role fields can be added later without reworking this feature's foundation.
- Q: Should the extensibility mechanism stay a documented convention only (demonstrated once via Doctor's existing specialty), or should this feature actually act on it now — moving specialty to its own table and adding a real Patient-only insurance section? → A: Act on it now. Move the Doctor's specialty into its own dedicated table, and add a new dedicated table for the Patient with three new optional fields: insurance name, group ID, and member ID.

## User Scenarios & Testing *(mandatory)*

<!--
  IMPORTANT: User stories should be PRIORITIZED as user journeys ordered by importance.
  Each user story/journey must be INDEPENDENTLY TESTABLE - meaning if you implement just ONE of them,
  you should still have a viable MVP (Minimum Viable Product) that delivers value.
-->

### User Story 1 - Any logged-in user updates their own personal information (Priority: P1)

As any logged-in user (System Admin, Clinic Admin, Doctor, or Patient), I want to open an Edit
Profile page from my account menu and update my own personal details (name, date of birth,
address), so my information stays accurate without needing anyone else's help.

**Why this priority**: This is the entire feature — a single, universal self-service page every
role can use, replacing the currently-disabled "Edit profile" menu item. There is no smaller
independently-valuable slice than this.

**Independent Test**: Can be fully tested by logging in as each of the four roles, opening the
account menu, choosing "Edit profile," changing a field (e.g., last name), saving, and confirming
the change is reflected the next time the profile is viewed (e.g., reopening Edit Profile, or
wherever that field is displayed elsewhere in the app, such as the title bar's user name).

**Acceptance Scenarios**:

1. **Given** a logged-in user of any role, **When** they open their account menu and select "Edit
   profile," **Then** they are taken to an Edit Profile page pre-filled with their own current
   information.
2. **Given** a user has opened Edit Profile, **When** they change one or more editable fields to
   valid values and save, **Then** the change is persisted and confirmed with a clear success
   message, and the updated values are reflected wherever their profile is subsequently viewed.
3. **Given** a user has opened Edit Profile, **When** they submit invalid data (e.g., a required
   field left blank), **Then** the page shows a clear validation error and does not save.
4. **Given** a Doctor opens Edit Profile, **When** the page loads, **Then** it also includes their
   specialty as an editable field, in addition to the fields every role can edit.
5. **Given** a Patient opens Edit Profile, **When** the page loads, **Then** it also includes
   insurance name, group ID, and member ID as editable fields (all optional — none are required to
   save), in addition to the fields every role can edit.
6. **Given** a user has unsaved changes on the Edit Profile page, **When** they navigate away
   without saving, **Then** those changes are not persisted (no partial/implicit save).

---

### Edge Cases

- What happens if a user submits the form without changing anything? Saving with unchanged values
  succeeds the same as any other save (treated as a no-op update, not an error).
- What happens if two of a user's own sessions (e.g., two open tabs) both edit and save the profile
  at different times? The most recently saved version wins, consistent with how other single-record
  edits in this application (e.g., Clinic Settings' profile form) already behave.
- What happens if a required field (name, date of birth, address) is cleared entirely? The existing
  field-level validation used elsewhere in the app (e.g., onboarding forms) applies here too — the
  save is blocked with a clear inline error until the field is valid again.
- What happens to a Patient who is associated with more than one clinic? Their profile is a single
  record shared across every clinic they're linked to (as it already is today) — editing it here
  updates that one record, visible consistently everywhere it's already shown today.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The application MUST replace the currently disabled "Edit profile" item in the
  account (user name) dropdown menu with an active link that navigates to a new Edit Profile page,
  for every logged-in role.
- **FR-002**: The Edit Profile page MUST load and display the current user's own first name, last
  name, date of birth, and address, pre-filled and ready to edit.
- **FR-003**: The Edit Profile page MUST allow the current user to change their first name, last
  name, date of birth, and address, and save those changes.
- **FR-004**: For a user with the Doctor role specifically, the Edit Profile page MUST also display
  and allow editing of their specialty.
- **FR-005**: The Edit Profile page MUST NOT allow editing a Clinic Admin's or Doctor's associated
  clinic, or a Clinic's own name/registered ID/working hours — those remain governed by the existing
  Clinic Settings screen, not this page.
- **FR-006**: The Edit Profile page's email address field MUST be shown as read-only (not editable)
  — changing the email used to sign in is out of scope for this feature, consistent with how
  changing a password already has its own separate, dedicated screen rather than being bundled into
  general profile editing.
- **FR-007**: The application MUST validate all editable fields using the same validation rules
  already applied to the same fields elsewhere (e.g., during onboarding) — required fields cannot be
  left blank, and the save is blocked with a clear inline error until corrected.
- **FR-008**: When a save succeeds, the application MUST show a clear success confirmation,
  consistent with how other successful saves in the app are confirmed (e.g., Clinic Settings' "Save
  profile").
- **FR-009**: When a save fails (e.g., a server-side error), the application MUST show a clear error
  message and leave the user's entered (unsaved) values in place so they don't need to re-enter them.
- **FR-010**: The Edit Profile page MUST visually follow the same shared design/styling already
  established for the rest of the application's forms (spacing, card layout, field styling,
  typography) rather than introducing a one-off look.
- **FR-011**: The Edit Profile page MUST be reachable only by a logged-in user editing their own
  information — there is no way for one user to view or edit another user's profile through this
  page.
- **FR-012**: The underlying design of a user's own profile (how it is structured, stored, and
  exposed to the Edit Profile page) MUST be built so that additional fields can be added for one
  role in the future without reworking this feature's foundation or affecting how other roles'
  profiles are stored or edited. This feature acts on that requirement now (not just documents it):
  Doctor-only and Patient-only details are each modeled and stored independently of the shared
  fields every role has (FR-002/FR-003) and independently of each other, per FR-004 and FR-013.
- **FR-013**: For a user with the Patient role specifically, the Edit Profile page MUST also
  display and allow editing of three insurance-related fields: insurance name, group ID, and member
  ID. All three are optional — a Patient can save their profile with any or all of them left blank.

### Key Entities

- **User's own profile**: The subset of an existing user account's own information that this
  feature exposes for self-editing — first name, last name, date of birth, and address, common to
  every role (FR-002/FR-003); specialty, specific to the Doctor role (FR-004); and insurance name,
  group ID, and member ID (all optional), specific to the Patient role (FR-013). Everything else
  about the account (email/login identity, password, role, clinic association, and — for a Clinic
  Admin/Doctor — the clinic's own settings) is unaffected by this feature and continues to be
  managed exactly as it is today. Per FR-012, the Doctor-specific and Patient-specific details are
  each modeled as their own independent extension of the shared profile, not as more fields bolted
  onto one shared record — so a future role-specific addition follows the same pattern as a small,
  isolated change, not a redesign.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: 100% of logged-in roles (System Admin, Clinic Admin, Doctor, Patient) can reach and
  successfully use the Edit Profile page from their account menu.
- **SC-002**: A user can update their own name, date of birth, or address and see the change
  reflected immediately after saving, without needing to log out and back in.
- **SC-003**: 100% of invalid submissions (e.g., a blank required field) are caught with a clear,
  in-page error message, with zero invalid data reaching storage.
- **SC-004**: In a visual review, the Edit Profile page is judged consistent with the rest of the
  application's shared form styling, with no reviewer identifying it as visually inconsistent.
- **SC-005**: A future feature that adds a new role-specific profile field can do so as a small,
  additive change to this feature's foundation — without redesigning how any other role's profile
  is stored, displayed, or edited. This is demonstrated concretely by this feature itself shipping
  two independent role-specific extensions (Doctor's specialty, Patient's insurance fields) without
  either one affecting the other or the shared fields every role has.
- **SC-006**: 100% of Patients can save their profile with insurance name, group ID, and member ID
  all left blank, with no validation error blocking the save.

## Assumptions

- "Own information" is scoped to the personal fields already collected about every user at
  onboarding time — first name, last name, date of birth, address, and (Doctor only) specialty —
  not clinic-level settings, which remain the responsibility of the existing Clinic Settings screen.
- Email is read-only on this page (confirmed with the requester during specification): it is the
  account's login identifier, and changing it is treated the same way changing a password already
  is — as its own separate concern, out of scope for this general profile-editing feature.
- No additional re-authentication (e.g., re-entering a current password) is required to save profile
  changes through this page, consistent with how other non-credential self-service saves in the app
  (e.g., Clinic Settings' profile form) already behave.
- This feature does not change who can see a user's profile information elsewhere in the app (e.g.,
  a Clinic Admin viewing a Doctor's details) — it only adds a way for a user to edit their own.
- Building the per-role-extensible foundation now (FR-012, confirmed with the requester during
  clarification) means this feature's design work is scoped slightly wider than just the fields
  every role shares — it also includes two concrete, independently-modeled role-specific
  extensions: Doctor's specialty (moved off the shared profile record into its own Doctor-specific
  storage) and Patient's three optional insurance fields (FR-013, added as their own independent
  Patient-specific storage). No other role-specific field beyond these two is introduced by this
  feature.
- Insurance name, group ID, and member ID are plain, freeform identifying values (matching how
  every other short text field in this application, e.g. Clinic's Registered ID, is validated) —
  no format, length, or checksum validation beyond them being optional is required.
