# Feature Specification: UI Visual Redesign & Restyling

**Feature Branch**: `008-ui-visual-redesign`

**Created**: 2026-08-21

**Status**: Draft

**Input**: User description: "User interface re-design and styling. I have attached the screenshots and generated html code from a design tool. No functionality will change. The screens are based on angular material, which is the current library being used. You do not need to use the code as it is. The html code is only for reference."

## User Scenarios & Testing *(mandatory)*

<!--
  IMPORTANT: User stories should be PRIORITIZED as user journeys ordered by importance.
  Each user story/journey must be INDEPENDENTLY TESTABLE - meaning if you implement just ONE of them,
  you should still have a viable MVP (Minimum Viable Product) that delivers value.
-->

### User Story 1 - Refreshed look for core account & clinic screens (Priority: P1)

As any user of the appointment scheduler (system admin, clinic admin, doctor, or patient), when I use the login screen, the clinic onboarding form, and the clinic settings screen, I see the updated visual design (spacing, typography, floating labels, card layout) shown in the supplied reference mockups, while every field, button, and action continues to work exactly as it does today.

**Why this priority**: These are the first screens most users encounter (login, onboarding) and the foundational settings screen; a visibly refreshed look here has the highest impact on perceived product quality and de-risks the rest of the restyling work.

**Independent Test**: Can be fully tested by opening the login screen, the clinic onboarding form, and the clinic settings screen, comparing their layout/spacing/typography against the reference mockups, and confirming every existing action (log in, submit onboarding, save profile, save working hours) still produces the same result as before the restyle.

**Acceptance Scenarios**:

1. **Given** a user opens the login screen, **When** the page renders, **Then** its layout, spacing, and input styling match the reference mockup while the email/password fields and "Log in" action behave exactly as before.
2. **Given** a clinic admin opens the clinic onboarding form, **When** the page renders, **Then** the "Clinic details" and "First clinic admin" sections use the updated field/label/section styling from the mockup while all fields, validation, and the "Onboard clinic" submission behave exactly as before.
3. **Given** a clinic admin opens the clinic settings screen, **When** the page renders, **Then** the "Profile" and "Working hours" sections use the updated styling from the mockup while "Save profile" and "Save working hours" continue to persist the same data as before.

---

### User Story 2 - Refreshed look for list & management screens (Priority: P2)

As a clinic admin or system admin, when I view the Doctors list, Patients list, or the system admin's Registered Clinics dashboard, I see the updated table styling (headers, sorting indicators, row spacing, pagination controls) shown in the reference mockups, while search, sort, pagination, and row actions continue to work exactly as they do today.

**Why this priority**: These data-table screens are used frequently for day-to-day clinic operations; restyling them delivers visible value across the most-used management workflows, but depends on the shared visual foundation established in User Story 1.

**Independent Test**: Can be fully tested by opening the Doctors list, Patients list, and Registered Clinics dashboard, comparing table header/row/pagination styling against the reference mockups, and confirming sorting, pagination, and view/edit row actions still function identically to before the restyle.

**Acceptance Scenarios**:

1. **Given** a clinic admin opens the Doctors list, **When** the page renders, **Then** the table header, sort indicators, row styling, and pagination controls match the reference mockup while sorting and pagination continue to return the same results as before.
2. **Given** a clinic admin opens the Patients list, **When** the page renders, **Then** the table and "Add a new patient" action use the updated styling from the mockup while the underlying data and navigation behave exactly as before.
3. **Given** a system admin opens the Registered Clinics dashboard, **When** the page renders, **Then** the table, pagination footer, and row action icons match the reference mockup while "View", "Edit", and "Register new clinic" continue to work exactly as before.

---

### User Story 3 - Refreshed look for the appointment scheduling flow (Priority: P3)

As a patient or clinic staff member, when I use the schedule-appointment screen, I see the updated calendar, doctor-selection, and duration/confirm styling shown in the reference mockup, while selecting a doctor, picking a date, choosing a duration, and confirming the appointment continue to work exactly as before.

**Why this priority**: Scheduling is a core workflow but is a single, self-contained screen; it can be restyled last without blocking the higher-traffic screens in User Stories 1 and 2.

**Independent Test**: Can be fully tested by opening the schedule-appointment screen, comparing the doctor-selector, calendar, duration toggle, and confirm button against the reference mockup, and confirming a full booking still succeeds with the same result as before the restyle.

**Acceptance Scenarios**:

1. **Given** a user opens the schedule-appointment screen, **When** the page renders, **Then** the doctor dropdown, calendar grid, appointment-duration control, and "Confirm" action match the reference mockup while selecting a doctor, date, and duration and confirming an appointment continue to behave exactly as before.

---

### User Story 4 - Consistent look across every remaining screen (Priority: P4)

As any user of the appointment scheduler, when I use a screen that has no supplied mockup (change-password, doctor onboarding form, patient onboarding form, doctor home dashboard, patient home dashboard, clinic-admin home dashboard, appointments list, doctor schedule/leave management), I see the same refreshed visual language (spacing, typography, component treatment) applied consistently, extrapolated from the closest analogous mocked screen, while every action on those screens continues to work exactly as before.

**Why this priority**: These screens complete the visual consistency of the whole application, but the highest-traffic and best-referenced screens (User Stories 1-3) establish the design patterns these screens then reuse, so this work follows them.

**Independent Test**: Can be fully tested by opening each remaining screen, confirming its spacing/typography/component treatment now matches the pattern of its closest mocked analog (e.g., doctor/patient onboarding forms match the clinic onboarding form's pattern; home dashboards and the appointments list match the mocked list/dashboard pattern), and confirming every existing action on those screens still behaves exactly as before.

**Acceptance Scenarios**:

1. **Given** a user opens the change-password screen or any onboarding form without a supplied mockup, **When** the page renders, **Then** its field, label, and section styling follows the same pattern established by the mocked onboarding/login screens, while submitting the form continues to behave exactly as before.
2. **Given** a user opens a home dashboard or the appointments list, **When** the page renders, **Then** its layout and any tables/cards follow the pattern established by the mocked list/dashboard screens, while all existing navigation and data continue to behave exactly as before.

---

### Edge Cases

- What happens on screens without a supplied mockup (e.g., change-password, doctor/patient onboarding forms, doctor/patient home dashboards, form validation-error states, empty list states, loading states)? These MUST be restyled by extending the same new visual language, following the closest analogous mocked pattern (e.g., other onboarding forms follow the clinic onboarding form's field/section/label treatment; other list/dashboard screens follow the doctors/patients list or clinics dashboard's table/pagination treatment) rather than being left on the old styling.
- How does the restyle behave at narrow (mobile/tablet) viewport widths, since the reference mockups are fixed-width desktop renders? Existing responsive behavior MUST be preserved or improved, never regressed.
- How do restyled table/list screens behave when there are zero rows, or many more rows than fit on one page? Empty and paginated states MUST remain usable and visually consistent with the new style.
- What happens to interactive states (hover, focus, disabled, error) on restyled inputs, buttons, and table rows that aren't explicitly shown in the static mockups? They MUST remain visually distinguishable and consistent with the rest of the shared theme, per the existing accessibility requirements.
- What happens where a mocked screen's font (Inter, system-ui) differs from the app-wide standardized font (Roboto)? The mockups' font choice MUST be overridden with Roboto so every screen — mocked or extrapolated — uses the one standardized typeface.
- What happens where a mockup's color (e.g., the #1a65c6/#3b82f6/#2563eb blues) differs from the existing shared Material theme palette? The mockup's layout, spacing, and component treatment MUST be adopted, but its specific colors MUST be overridden with the existing shared theme palette from feature 002-frontend-material-theme.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The application MUST visually restyle the login screen, clinic onboarding form, clinic settings screen, doctors list, patients list, schedule-appointment screen, and system admin "Registered Clinics" dashboard to match the layout, spacing, typography, and component treatment shown in the supplied reference mockups.
- **FR-002**: The restyle MUST be implemented using the application's existing Angular Material component library and existing shared theming mechanism (established in feature 002-frontend-material-theme) rather than introducing the reference mockups' HTML/Tailwind markup as-is.
- **FR-003**: No functional behavior MUST change as a result of this restyle: every field, validation rule, button, link, sort/pagination control, and navigation action on the affected screens MUST continue to produce the same outcome as before the restyle.
- **FR-004**: The application MUST also extend the same refreshed visual language (spacing, typography, component treatment) to every other existing screen that has no supplied mockup — including the change-password screen, doctor onboarding form, patient onboarding form, doctor home dashboard, patient home dashboard, clinic-admin home dashboard, appointments list, and doctor schedule/leave management screens — by following the closest analogous mocked screen's pattern, so the entire application is visually consistent, not only the seven explicitly mocked screens.
- **FR-005**: All restyled screens MUST continue to meet the WCAG 2.1 AA color-contrast requirements established in feature 002-frontend-material-theme.
- **FR-006**: All restyled screens MUST continue to meet the application's existing responsive-layout behavior; the restyle MUST NOT be implemented in a way that only works at the fixed desktop widths shown in the reference mockups.
- **FR-007**: The restyle MUST reuse the application's existing shared Material theme color palette (the custom Azure/Blue Material 3 composition established in feature 002-frontend-material-theme) consistently across every screen; the reference mockups' own blue tones (e.g., #1a65c6, #3b82f6, #2563eb) MUST NOT be introduced as replacement colors — only the mockups' layout, spacing, and component treatment are adopted.
- **FR-008**: The restyle MUST standardize on Roboto as the single shared typeface applied consistently across every screen, overriding the different font families shown across individual reference mockups (Inter, system-ui) and requiring no additional font loading beyond what Angular Material already provides.

### Key Entities

*(Not applicable — this feature changes visual presentation only and introduces no new data entities.)*

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: 100% of the seven identified screens (login, clinic onboarding, clinic settings, doctors list, patients list, schedule appointment, system admin clinics dashboard) visually match the reference mockups' layout, spacing, and component styling, verified by side-by-side visual review.
- **SC-002**: 100% of existing automated tests and manual smoke checks for every restyled screen's functionality continue to pass after the restyle, with zero regressions in field behavior, validation, sorting, pagination, or navigation, across both the explicitly mocked screens and the extrapolated ones.
- **SC-003**: 100% of restyled screens (mocked and extrapolated) continue to pass WCAG 2.1 AA color-contrast checks.
- **SC-004**: In a visual review, at least 90% of reviewers agree that every screen in the application — mocked and extrapolated alike — "looks and feels consistent" with the rest of the application, with zero screens left on the prior visual style.

## Assumptions

- The seven screens explicitly covered by the supplied screenshots/HTML (login, clinic onboarding, clinic settings, doctors list, patients list, schedule appointment, system admin clinics dashboard) map one-to-one to the existing Angular routes/components already implemented for those flows; no new screens or routes are introduced.
- The reference HTML files (Tailwind CSS, custom "material-input"/"floating-label" mimicry) are visual reference only; the actual implementation continues to use Angular Material components and the project's existing centralized theming approach (feature 002-frontend-material-theme), re-skinned to match the mockups' spacing, layout, and typography rather than being reproduced as literal Tailwind markup.
- Icons shown via Font Awesome in some mockups (doctor/patient/scheduling/system-admin screens) are illustrative; the implementation uses Angular Material's existing icon system to achieve an equivalent visual result rather than adding a new icon library dependency.
- This feature is purely presentational: no new fields, validations, permissions, API contracts, or data are introduced; all forms and lists continue to submit to and read from the same existing backend endpoints.
- The application's existing shared Material theme palette (feature 002-frontend-material-theme) is retained; only the mockups' layout, spacing, and component treatment are adopted, not their specific blue color values. This was confirmed with the requester during specification.
- Roboto is adopted as the single app-wide typeface, since Angular Material already ships it by default; the Inter and system-ui fonts shown in some reference mockups are not carried into the implementation. This was confirmed with the requester during specification.
- Beyond the seven explicitly mocked screens, every other existing screen (change-password, doctor/patient onboarding forms, doctor/patient home dashboards, appointments list, doctor schedule/leave management, and error/empty/loading states) is also restyled in this feature by following the closest analogous mocked screen's pattern, so the whole application ends up visually consistent rather than a subset of it. This was confirmed with the requester during specification.
