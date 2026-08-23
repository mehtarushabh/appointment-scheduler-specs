# Feature Specification: Onboarding Action Feedback & Post-Success Navigation

**Feature Branch**: `004-onboarding-feedback-navigation`

**Created**: 2026-08-19

**Status**: Draft

**Input**: User description: "Feature APP-8: Onboarding Action Feedback & Post-Success Navigation. Today, when a System Admin, Clinic Admin onboards a clinic, doctor, patient, or another clinic admin, a successful submission gives no clear confirmation (only a small, easy-to-miss inline message) and the user is left sitting on the same form instead of being taken anywhere useful; a failed submission likewise only shows a small inline message. We need a generalized, application-wide feedback mechanism: after any onboarding action completes, the user must see a temporary toast notification. On success, the toast has a light green background with a dark green border and states what was created, e.g. \"Clinic Riverside Clinic onboarded successfully.\" On failure, the toast has a red background/border and states the reason for the failure, e.g. \"Same clinic ID already exists\" or another server-provided error message. This feedback mechanism must be generalized/reusable so any current or future action in the application (not just onboarding) can trigger a success or failure toast the same way. Additionally, specifically for the System Admin onboarding a clinic flow: after a successful clinic onboarding, the System Admin must be automatically returned to their Home page, which currently does not happen (the user stays stranded on the clinic onboarding form). The toast must not require the user to take any action to dismiss it (it disappears on its own after a few seconds), and must not block interaction with the rest of the page while visible."

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Clear confirmation after any onboarding action (Priority: P1)

As a System Admin or Clinic Admin, when I submit an onboarding form (clinic, clinic admin, doctor,
or patient) and it succeeds, I want an unmistakable, clearly-worded confirmation naming what was
just created, so I know my action actually worked without having to hunt for a small line of text
on the page.

**Why this priority**: This is the core complaint driving the feature — today's confirmation is so
easy to miss that a user (as observed directly) can complete a successful action and not realize it
worked. Without this, every other part of the feature has nothing to display.

**Independent Test**: Submit a valid clinic onboarding, doctor onboarding, patient onboarding, and
clinic admin onboarding, one at a time, and confirm each shows a success toast naming the
created record, disappearing on its own after a few seconds without further input.

**Acceptance Scenarios**:

1. **Given** a System Admin submits a valid new clinic (with its first Clinic Admin), **When** the
   clinic is created, **Then** a toast appears with a light green background and a dark green
   border containing a message that names the clinic, e.g. "Clinic Riverside Clinic onboarded
   successfully."
2. **Given** a Clinic Admin submits a valid new doctor, patient, or clinic admin, **When** the
   record is created, **Then** a toast appears with the same light-green/dark-green-border styling,
   naming what was created.
3. **Given** a success toast is showing, **When** a few seconds pass with no user action, **Then**
   the toast disappears on its own.
4. **Given** a success toast is showing, **When** the user continues interacting with the page
   (e.g., clicking another control), **Then** the toast does not block or interfere with that
   interaction.

---

### User Story 2 - Clear explanation when an onboarding action fails (Priority: P1)

As a System Admin or Clinic Admin, when I submit an onboarding form and it fails (e.g., a duplicate
clinic ID or email already in use), I want an unmistakable notification explaining why it failed,
so I understand what to fix without having to search the page for a small error line.

**Why this priority**: Equally foundational to User Story 1 — failure feedback is the other half of
"the user always knows what happened," and today's failure feedback has the identical
easy-to-miss problem as the success case.

**Independent Test**: Submit a clinic onboarding with a duplicate Registered ID, and a doctor/
patient/clinic-admin onboarding with a duplicate email, one at a time, and confirm each shows a
failure toast with the server's explanation, disappearing on its own.

**Acceptance Scenarios**:

1. **Given** a System Admin submits a clinic whose Registered ID is already used by another clinic,
   **When** the submission is rejected, **Then** a toast appears with a red background/border
   containing the server's explanation, e.g. "Same clinic ID already exists."
2. **Given** any onboarding submission is rejected for any other reason (e.g., an email already in
   use), **When** the rejection is returned, **Then** a toast appears with the same red styling,
   containing that specific reason.
3. **Given** a failure toast is showing, **When** a few seconds pass with no user action, **Then**
   the toast disappears on its own, the same as a success toast.

---

### User Story 3 - Returned to Home after successfully onboarding a clinic (Priority: P2)

As a System Admin, after I successfully onboard a new clinic, I want to be taken back to my Home
page automatically, so I land somewhere useful (where I can see the clinic I just added in the
Registered Clinics list) instead of being stranded on the now-empty onboarding form.

**Why this priority**: A concrete, currently-broken behavior the requester directly observed while
testing; it depends on User Story 1 existing first (the confirmation must still be visible even
though the page is about to change), so it is sequenced after the shared feedback mechanism.

**Independent Test**: Log in as a System Admin, onboard a new clinic successfully, and confirm the
browser ends up on the Home page (with the success toast having been shown) rather than remaining
on the clinic onboarding form.

**Acceptance Scenarios**:

1. **Given** a System Admin is on the clinic onboarding form, **When** they submit a valid clinic
   and it is created successfully, **Then** they are automatically taken to their Home page.
2. **Given** the System Admin has just been returned to Home after onboarding a clinic, **When**
   they look at the Registered Clinics list, **Then** the newly onboarded clinic appears in it.

---

### User Story 4 - One reusable feedback mechanism for the whole application (Priority: P3)

As a developer extending the application, I want a single, shared way to show a success or failure
toast, so that any future action beyond onboarding (not just today's four onboarding forms) gets
the same consistent confirmation/error experience without re-inventing it screen by screen.

**Why this priority**: This is a quality/consistency property of how Stories 1–2 are delivered
rather than a separate user-visible behavior on its own, so it is validated alongside them rather
than independently demonstrated to an end user.

**Independent Test**: Confirm that the success and failure toasts shown across all four onboarding
forms (Story 1 and 2) are produced through the same shared mechanism and carry identical visual
styling, rather than each form implementing its own separate notification.

**Acceptance Scenarios**:

1. **Given** two different onboarding forms each trigger a success toast, **When** their toasts are
   compared, **Then** they share identical styling (background, border, positioning, timing) and
   differ only in message text.
2. **Given** two different onboarding forms each trigger a failure toast, **When** their toasts are
   compared, **Then** they share identical styling and differ only in message text.

---

### Edge Cases

- What happens if a user triggers a second onboarding action while a toast from a previous action
  is still visible? The new toast's message MUST be the one shown; the user is not left looking at
  a stale confirmation from a prior action.
- What happens if the failure reason returned by the server is missing or unreadable? A generic,
  clearly-worded fallback failure message MUST be shown rather than a blank or broken toast.
- What happens if a success toast is still visible at the moment the clinic-onboarding redirect to
  Home fires? The toast MUST remain visible and finish its own display duration on the Home page
  rather than being cut off by the navigation.
- What happens if the user manually navigates away before a toast's display duration elapses? The
  toast is dismissed; no error results from the interruption.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The system MUST provide a single, shared feedback mechanism (a temporary toast
  notification) that any part of the application can use to report the outcome of a user-initiated
  action, so no screen needs its own separate notification style.
- **FR-002**: Upon successful completion of any of the four onboarding actions (clinic, clinic
  admin, doctor, patient), the system MUST show a success toast naming the specific record that was
  created (e.g., including the clinic's name, or the new user's name, as applicable).
- **FR-003**: A success toast MUST use a light green background with a dark green border,
  consistently across every screen that shows one.
- **FR-004**: Upon failure of any of the four onboarding actions, the system MUST show a failure
  toast containing the specific reason for the failure as provided by the system (e.g., "Same
  clinic ID already exists," "Email already in use"); if no specific reason is available, a generic
  failure message MUST be shown instead of an empty or broken toast.
- **FR-005**: A failure toast MUST use a red background with a dark red/red border, consistently
  across every screen that shows one, and MUST be visually distinct from a success toast at a
  glance.
- **FR-006**: A toast (success or failure) MUST dismiss itself automatically after a short,
  consistent duration without requiring the user to take any action to close it.
- **FR-007**: A toast MUST NOT block or prevent the user from interacting with the rest of the page
  while it is visible.
- **FR-008**: When a System Admin successfully onboards a clinic, the system MUST automatically
  navigate the System Admin to their Home page immediately after showing the success toast is
  triggered, rather than leaving them on the clinic onboarding form.
- **FR-009**: The clinic onboarding form MUST reset to an empty state on successful submission,
  consistent with the existing behavior of the other three onboarding forms, whether or not the
  user is subsequently navigated away.
- **FR-010**: If a new onboarding action is submitted while a toast from a previous action is still
  visible, the system MUST replace the visible toast with the new action's toast rather than
  stacking or queuing multiple toasts.

### Key Entities

- **Toast Notification**: A short-lived, self-dismissing message shown to the user reporting the
  outcome of an action. Has a type (success or failure), each with its own fixed background/border
  styling, and a message describing the specific outcome (e.g., naming what was created, or
  explaining why an action failed).

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: 100% of successful onboarding submissions (clinic, clinic admin, doctor, patient)
  show a success toast naming what was created.
- **SC-002**: 100% of failed onboarding submissions show a failure toast containing the specific
  failure reason (or a generic fallback when no specific reason is available).
- **SC-003**: In a usability check, users notice the outcome of an onboarding submission (success or
  failure) without being told to look for it, on their first attempt, at least 95% of the time —
  compared to the prior easy-to-miss inline text.
- **SC-004**: 100% of successful clinic onboardings result in the System Admin being on the Home
  page, with the newly onboarded clinic visible in the Registered Clinics list, within the same
  interaction (no extra manual navigation required).
- **SC-005**: Every toast shown anywhere in the application, across at least the four onboarding
  screens, is visually identical in styling for a given outcome type (success vs. failure), varying
  only in message text.

## Assumptions

- This feature reuses the existing onboarding flows and their existing success/failure signals from
  Feature 001 (Foundation & User Onboarding); it changes how those outcomes are communicated to the
  user and, for clinic onboarding specifically, what happens immediately after success — it does
  not change any onboarding business rule (validation, uniqueness checks, etc.).
- "A few seconds" for auto-dismissal follows standard toast/snackbar conventions (on the order of
  3-5 seconds) long enough to read a short sentence without requiring the user to act.
- Only the clinic-onboarding flow (System Admin) gains a post-success redirect in this feature,
  since it is the one specifically observed to strand the user on an empty form with nowhere useful
  to go. The doctor, patient, and clinic-admin onboarding forms are typically used to add several
  records in a row, so they continue to reset and remain on the same form after a success toast,
  consistent with today's behavior; the toast alone resolves the "was I told it worked" problem for
  those three flows. Redirecting Clinic Admin flows after every submission is out of scope here and
  can be revisited if requested separately.
- The toast mechanism is visual/UI-only; it does not change any API contract, error code, or
  validation rule defined in Feature 001.
- Only one toast is visible at a time; rapid, repeated actions replace rather than queue prior
  toasts, per FR-010.
- The toast's exact green/red color values follow the shared Material theme established in Feature
  002, applied as a new success/failure treatment within that theme, rather than introducing
  colors outside of it.
