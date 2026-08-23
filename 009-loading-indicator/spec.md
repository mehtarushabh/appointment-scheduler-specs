# Feature Specification: Global API Loading Indicator

**Feature Branch**: `009-loading-indicator`

**Created**: 2026-08-22

**Status**: Draft

**Input**: User description: "Loading animation. We need to add loading animation to all pages. When an api response the loading animation should show. Use font awesome <i class=\"fa-solid fa-spinner\"></i> and animate it."

## User Scenarios & Testing *(mandatory)*

<!--
  IMPORTANT: User stories should be PRIORITIZED as user journeys ordered by importance.
  Each user story/journey must be INDEPENDENTLY TESTABLE - meaning if you implement just ONE of them,
  you should still have a viable MVP (Minimum Viable Product) that delivers value.
-->

### User Story 1 - Clear feedback while any action is in progress (Priority: P1)

As any user of the appointment scheduler (system admin, clinic admin, doctor, or patient), when I trigger an action that talks to the server (logging in, submitting a form, saving settings, loading a list, booking an appointment), I see an animated spinner immediately, so I know the application registered my action and is working rather than appearing frozen or unresponsive.

**Why this priority**: Without any in-progress feedback, users on a slow connection or a slow server response can't tell whether their click worked at all, leading to repeated submissions (e.g., double-booking, duplicate onboarding) and a perception that the app is broken. This is the single highest-value, lowest-risk improvement available across the whole app.

**Independent Test**: Can be fully tested by triggering any single action that calls the backend (e.g., logging in, opening the doctors list, submitting the clinic onboarding form) on a throttled/slow connection and confirming the spinner appears the moment the request starts and disappears the moment the response (success or failure) arrives.

**Acceptance Scenarios**:

1. **Given** any page in the application, **When** the page makes a request to the server (e.g., loading a list on navigation, or submitting a form), **Then** an animated spinner appears immediately and remains visible for the entire duration the request is in flight.
2. **Given** the spinner is visible because a request is in flight, **When** the server responds — whether the request succeeds or fails — **Then** the spinner disappears immediately and the existing success/error feedback (e.g., toast notifications, inline error messages) is shown exactly as it is today.
3. **Given** two or more requests are in flight at the same time (e.g., a page that loads multiple pieces of data at once), **When** some of those requests finish while others are still pending, **Then** the spinner remains visible continuously until the last of them finishes, without flickering off and back on in between.

---

### Edge Cases

- What happens if a request never completes (e.g., the backend is unreachable, or a request times out)? The spinner MUST NOT spin forever with no way out — it disappears once the underlying request fails/errors out, exactly as it would for any other failure, and the existing error-handling feedback (toast/inline error) still applies.
- What happens on the login screen specifically, before the user is authenticated? The indicator MUST still show while the login request itself is in flight, since that is the first place users would notice an unresponsive app.
- What happens if a user navigates away from a page while one of its requests is still pending? The indicator MUST NOT get stuck showing after navigation just because an abandoned request from the previous page hasn't resolved yet.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The application MUST show an animated loading spinner (Font Awesome's spinner glyph, spinning) whenever at least one request to the backend is in flight, on every page/screen in the application.
- **FR-002**: The application MUST hide the loading spinner as soon as no requests to the backend remain in flight.
- **FR-003**: When multiple requests to the backend are in flight at overlapping times, the application MUST show a single, continuous spinner for the entire span from the first request starting to the last one finishing, without visibly flickering off between individual requests completing.
- **FR-004**: The loading spinner MUST be shown for every request made through the application's shared HTTP client, without requiring each individual screen/component to opt in or wire it up itself.
- **FR-005**: The loading spinner's appearance and disappearance MUST NOT change or delay any existing success/error feedback (toast notifications, inline form errors, validation messages) — it is purely an additional in-progress indicator layered on top of current behavior.
- **FR-006**: While the loading spinner is visible, the application MUST block user interaction with the rest of the page (a full-screen, dimmed overlay with the spinner centered on top) — the user cannot click, type, or otherwise interact with anything else until the in-flight request(s) finish. This also prevents duplicate submissions (e.g., double-clicking a submit button) as a side effect.
- **FR-007**: The loading spinner MUST be visually consistent with the rest of the application's shared theme (e.g., using the theme's primary color) rather than introducing a one-off style.

### Key Entities

*(Not applicable — this feature is a UI/interaction behavior layered on existing requests; it introduces no new data entities.)*

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: 100% of requests to the backend, across every page in the application, show the loading spinner for their full in-flight duration, verified by a manual pass through every major screen on a throttled connection.
- **SC-002**: The spinner appears within 100ms of a request starting and disappears within 100ms of the corresponding response (success or failure) arriving, so it reads as immediate rather than delayed.
- **SC-003**: In a review across screens that fire multiple simultaneous requests, the spinner is observed to stay continuously visible (no flicker) until every one of those requests has finished.
- **SC-004**: In a usability check, users on a deliberately slow/throttled connection report that they could always tell the application was "working" rather than "frozen" during a request.

## Assumptions

- "All pages" means every screen in the existing web application (login, onboarding forms, list/dashboard screens, scheduling flow, settings) — the indicator is wired once, centrally, to the application's shared HTTP client, rather than added individually per screen or per component.
- "When an api response" is interpreted as covering the entire request lifecycle — the spinner shows from the moment a request is sent until its response (success or failure) is received, not only at the instant the response arrives.
- Every request made through the application's existing shared HTTP client counts, including both data-loading requests (e.g., fetching a list on page load) and user-triggered actions (e.g., submitting a form) — there is no distinction between "background" and "foreground" requests in this application today.
- The spinner is implemented once, centrally (e.g., via the application's existing shared HTTP request pipeline), rather than by adding a loading flag to every individual component — this keeps the addition proportionate and consistent, per the project's existing preference for a single, explicit, shared pattern over duplicated per-component logic.
- No minimum-display-duration/anti-flicker delay is required beyond what FR-003 already covers for overlapping requests; a request that resolves near-instantly may show the spinner only very briefly, which is expected and acceptable.
- The spinner is a full-screen, blocking overlay (confirmed with the requester during specification): while any request is in flight, the rest of the page is not interactive, which also has the side benefit of preventing duplicate submissions from repeated clicks.
- The visual design of the spinner itself (size, exact placement) follows the application's existing shared Material theme (established in feature 002-frontend-material-theme) for color, and reuses the Font Awesome icon library already added to the project (feature 008-ui-visual-redesign) rather than introducing a new icon dependency.
