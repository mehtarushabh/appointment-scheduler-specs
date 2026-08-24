# Feature Specification: Address Autocomplete

**Feature Branch**: `015-address-autocomplete`

**Created**: 2026-08-23

**Status**: Draft

**Input**: User description: "Address autocomplete. While creating users or any other address field, we want to autocompleted the address as the user Types."

## Clarifications

### Session 2026-08-23

- Q: Should the country field remain a free-text box or become a dropdown of selectable countries? → A: A dropdown, not a text box.
- Q: Should the country dropdown list every country in the world, or only a short list of the countries this business actually operates in today? → A: Full/global list.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Getting an address right the first time (Priority: P1)

As anyone entering an address anywhere in the app — onboarding a new clinic, adding a doctor or
patient, editing a profile, or updating a clinic's settings — I want the system to suggest matching
addresses as I type, so I can pick the right one instead of typing every line myself and risking a
typo in the city, state, or postal code.

**Why this priority**: Address fields are entered constantly across onboarding and profile-
management flows, and a small typo (a wrong zip, a misspelled city) is an easy way for bad data to
enter the system. This is the entire value of the feature — there is no smaller, independently
valuable slice beneath it.

**Independent Test**: Can be fully tested by opening any one of the app's address fields, typing
part of a real address, confirming matching suggestions appear, picking one, and confirming the
address's fields are filled in correctly and remain editable — delivers value on its own regardless
of which other address field also gets it.

**Acceptance Scenarios**:

1. **Given** an address field with nothing typed yet, **When** the user types part of a real
   address, **Then** the system shows a list of matching suggestions after a few characters.
2. **Given** the system is showing suggestions, **When** the user picks one, **Then** the address's
   fields are filled in to match the selection.
3. **Given** the user has picked a suggestion, **When** they edit any field afterward, **Then**
   their edit is kept and is not overwritten by the system.
4. **Given** the user's real address doesn't appear among the suggestions, **When** they keep
   typing their own text instead of picking a suggestion, **Then** they can still complete and
   submit the address exactly as manual entry works today.
5. **Given** the suggestion source is temporarily unavailable, **When** the user types in the
   address field, **Then** they can still manually enter and submit a complete address.
6. **Given** a user opens any address form, **When** the form is displayed, **Then** the country
   field appears first, before the other address fields, as a required dropdown the user can only
   select from — never type into.
7. **Given** a user is filling in the Address line 1 field, **When** they type part of a street
   address, **Then** a list of matching suggestions appears below that field and narrows as they
   keep typing.
8. **Given** a user looks at the Address line 2 field, **When** it is empty, **Then** its
   placeholder text indicates the field is optional.

---

### Edge Cases

- What happens when a typed address matches no suggestions at all (e.g., a brand-new or rural
  address)? The user must still be able to finish typing it manually and submit the form.
- What happens when the suggestion source is temporarily slow or unavailable? The field must keep
  working as a plain text input; suggestions are an enhancement, never a requirement to proceed.
- What happens to a unit/apartment/suite number (address line 2) when a suggestion is picked?
  Suggestion sources typically don't return it, so the user must still be able to add or edit it
  without it being cleared or overwritten later.
- What happens if the user picks a suggestion and then needs to correct part of it? Every field
  must remain fully editable after a suggestion is picked.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The system MUST show address suggestions below the Address line 1 field as the user
  types into it, narrowing the list of suggestions as more is typed.
- **FR-002**: The system MUST populate all of the address's fields — street, city, state/region,
  postal code, and country — as soon as the user selects one of the suggested addresses.
- **FR-003**: The system MUST let the user edit any field after picking a suggestion, and any such
  edit MUST NOT be overwritten by the system afterward.
- **FR-004**: The system MUST source its address suggestions from Google's address-lookup service.
- **FR-005**: The system MUST always allow the user to keep typing their own text even when
  suggestions are shown — picking a suggestion is never required for the address field to be
  considered complete.
- **FR-006**: The system MUST always allow a complete address to be entered and submitted
  manually, without depending on suggestions being available, whenever the suggestion source is
  slow, unavailable, or returns no matches.
- **FR-007**: The system MUST apply this behavior identically everywhere an address is collected
  today, regardless of the role of the person filling it in or which record the address belongs to.
- **FR-008**: The system MUST NOT change the stored shape of an address (the same street, city,
  state/region, postal code, and country fields collected today) — this feature changes only how
  those fields are filled in, not what is captured.
- **FR-009**: The system MUST leave every already-saved address unchanged; the new suggestion
  behavior applies only to addresses entered or edited going forward.
- **FR-010**: The country field MUST appear as the first field in every address form, MUST be a
  required dropdown listing every country, and MUST NOT allow free-text typing — the user can only
  choose one of the listed countries, replacing today's free-text country input, on every screen
  that collects an address.
- **FR-011**: The Address line 2 field MUST show placeholder text indicating it is optional,
  distinguishing it from the address's other, required fields.

### Key Entities *(include if feature involves data)*

- **Address**: the existing value object already collected on every clinic and person record
  (street line 1, street line 2, city, state/region, postal code, country). Unchanged in shape by
  this feature; only how it gets filled in changes — including country moving from free text to a
  required, first-position dropdown selection (Clarifications).

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: A user typing a real-world address sees relevant suggestions within a couple of
  seconds of pausing while typing, without leaving the field.
- **SC-002**: Picking a suggestion correctly fills in every field the suggestion covers, so the
  user never has to retype something the system already determined.
- **SC-003**: A user whose exact address isn't among the suggestions can still finish and submit
  the field by typing it manually, with no loss of the ability to complete the form.
- **SC-004**: The same suggestion behavior is available on every screen that asks for an address
  today, so users never experience it as present in some places and missing in others.
- **SC-005**: Every address saved from now on has an unambiguous, valid country value, since
  country can no longer be entered as free text.

## Assumptions

- This applies to every existing screen that collects an address today — onboarding a clinic, a
  Clinic Admin, a Doctor, or a Patient; editing a profile; and updating a clinic's own settings.
  Inspecting the app confirmed all six of these forms already render through the exact same
  shared, single address-input component, so this feature is one change applied uniformly, not six
  separate ones.
- Address suggestions are expected to be strongest for the country the business currently
  operates in, since every address on file today is domestic; an address from any other country
  remains fully enterable by hand even where suggestions are sparse or unavailable.
- Typing here includes pasting a complete address into the field; both suggestions and manual
  completion still apply.
- A "use my current location" shortcut is not part of this feature — suggestions are driven only
  by the text the user enters, not device location.
- No existing, already-saved address is re-validated, re-formatted, or flagged by this feature; it
  changes only the live data-entry experience for new or edited addresses going forward.
- The credential/configuration mechanics for the chosen address-lookup service (e.g., how its API
  key is supplied and kept out of source control) are a planning-level detail, to be worked out and
  documented in this feature's implementation plan rather than in this specification.
