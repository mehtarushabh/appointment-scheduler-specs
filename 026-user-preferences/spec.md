# Feature Specification: User Preferences

**Feature Branch**: `026-user-preferences`

**Created**: 2026-08-27

**Status**: Draft

**Input**: User description: "Implement userPreferences. In the editProfile section. Add a new section called "Preferences", These are settings that a user can choose. First setting in this story: "default landing page", show a dropdown to choose list of available pages and when they log in, it should take you to that page directly. "Home page" should be the default value. There will be lot of preferences added in the future, so keep the backend ready."

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Choosing where you land after logging in (Priority: P1)

Any logged-in user opens Edit Profile and finds a new "Preferences" section. There, they choose a
"Default landing page" from a dropdown listing the pages they're able to visit — for example, a
Clinic Admin could choose "Appointments" instead of always starting at Home. The next time they
log in, they go straight to that page instead of the role's usual Home page. Nobody who never
touches this setting notices any change — they keep landing on Home exactly as they do today.

**Why this priority**: This is the entire feature as requested. It also establishes the
"Preferences" section and its underlying mechanism that every future preference will reuse — this
one setting is the first tenant, not a one-off.

**Independent Test**: Log in as any role, open Edit Profile, set "Default landing page" to
something other than Home, log out, log back in, and confirm landing directly on the chosen page.
Then set it back to Home (or leave a second account untouched) and confirm that account still
lands on Home as before.

**Acceptance Scenarios**:

1. **Given** a user who has never set a preference, **When** they open Edit Profile, **Then** the
   Preferences section shows "Default landing page" set to "Home page".
2. **Given** a user viewing the "Default landing page" dropdown, **When** it opens, **Then** it
   lists Home page plus every page already available to that user's own role — never a page
   belonging to a different role.
3. **Given** a user who selects a page other than Home and saves, **When** they log out and log
   back in, **Then** they land directly on that page instead of Home.
4. **Given** a user who has saved a non-Home preference, **When** they are simply using the
   application (clicking around, refreshing a page mid-session), **Then** nothing about their
   current page is affected — this preference only acts at the moment of logging in.
5. **Given** a user saving their default landing page, **When** the save completes, **Then** no
   other Edit Profile section (Basic Information, Specialty, Personal Phone, Photo, etc.) is
   affected — this section saves independently, the same way every other Edit Profile section
   already does.

---

### Edge Cases

- What happens if a user's saved default landing page is no longer one of their available pages
  (e.g., a page is removed in a later release, or is no longer relevant to them)? They land on
  Home page instead — never a broken page or a failed login.
- What happens for a role with very few navigable pages (today, only one beyond Home)? The
  dropdown simply offers fewer choices — the mechanism itself doesn't change.
- What happens when a user changes their default landing page more than once? The most recently
  saved choice is the one used at the next login; there is no history of past choices.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: System MUST show a "Preferences" section in Edit Profile, for every role.
- **FR-002**: The Preferences section MUST let a user choose one "Default landing page" from a
  dropdown.
- **FR-003**: The dropdown's choices MUST be "Home page" plus every page already available to that
  user's own role — never a page belonging to a different role.
- **FR-004**: "Home page" MUST be the default value for any user who has never saved a preference.
- **FR-005**: Saving a "Default landing page" other than Home MUST cause that user's next
  successful login — and every login after that, until changed again — to take them directly to
  the chosen page instead of Home.
- **FR-006**: This preference MUST take effect only at the moment of a fresh login — it MUST NOT
  redirect a user away from whatever page they're currently on during normal use, page refreshes,
  or an already-active session resuming.
- **FR-007**: If a user's saved default landing page is no longer valid for them, the system MUST
  fall back to Home page rather than failing to log them in or showing a broken page.
- **FR-008**: Saving the Preferences section MUST NOT require submitting or affect any other Edit
  Profile section, matching how every other section already behaves independently.
- **FR-009**: The way a user's preferences are stored MUST support adding further preferences
  later without requiring existing users' already-saved preferences to be reset, migrated, or
  re-entered.

### Key Entities *(include if feature involves data)*

- **User Preferences**: A per-user collection of chosen settings. Holds one setting today —
  Default Landing Page, one of "Home page" or a page already available to that user's own role —
  and is designed to hold more settings later without disrupting whichever ones are already saved.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: A user can set their default landing page from Edit Profile in under 30 seconds.
- **SC-002**: 100% of logins for a user with a non-Home preference land them on their chosen page
  on the first try, not Home page.
- **SC-003**: A user who has never touched this preference experiences zero change in behavior —
  still lands on Home, exactly as before this feature existed.
- **SC-004**: A new preference can be added in the future without requiring any change to how
  existing users' already-saved preferences are stored or read.

## Assumptions

- **Storage approach**: The user's own suggestion — storing preferences as a flexible,
  schema-light structure (e.g., JSON) associated with the account, rather than one database column
  per preference — is the right direction for FR-009's extensibility requirement, and is confirmed
  as the technical approach in `/speckit-plan`'s research.md rather than repeated here, since HOW
  it's stored is an implementation detail this specification deliberately leaves out.
- **Available pages = existing top-level navigation**: "Every page already available to that
  user's own role" means the same pages that role already sees in the application's own
  navigation today (e.g., a Clinic Admin sees Clinic settings/Doctors/Patients/Appointments; a
  Patient sees Schedule appointment/Appointments; a System Admin sees Register new clinic) — no
  new page is introduced by this feature, and a role never sees another role's pages as a choice.
- **Login-time only, not session-restore**: FR-006 is deliberate — redirecting a user away from
  whatever they're actively doing just because a background session-restore happened (e.g., a
  page refresh) would be a jarring, unwanted interruption nobody asked for. This preference only
  ever acts at the moment credentials are freshly submitted and accepted.
- **No preference history**: Only the current value of each preference is kept; there's no need
  to look back at what a user previously had set.
