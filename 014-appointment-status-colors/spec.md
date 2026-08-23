# Feature Specification: Color-Coded Appointment Status

**Feature Branch**: `014-appointment-status-colors`

**Created**: 2026-08-23

**Status**: Draft

**Input**: User description: "For past appointments. If an appointment is cancelled, it should show in red color, completed in green color & scheduled in black color."

## Clarifications

### Session 2026-08-23

- Q: When an appointment's status is colored, what exactly gets the color? → A: Only the status word/text itself ("CANCELLED"/"COMPLETED") — never the whole row, and never a background color.
- Q: Besides the Appointments tab's two tables, which other appointment screens need this color-coding? → A: Apply it throughout all appointment screens. A codebase check confirms the Appointments tab's Scheduled/Past-appointments tables are the only screens that currently display an appointment's status as text at all — the home dashboard cards, the Doctor's "My schedule" leave tables, and the leave-conflict dialog don't show a status label today — so this is now the confirmed, exhaustive scope, stated as a standing rule ("wherever status text is shown") rather than a list tied to today's screens alone.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Telling an appointment's status apart at a glance (Priority: P1)

As anyone viewing an appointment's status anywhere in the application (Clinic Admin, Doctor, or
Patient), I want the status word itself to be shown in a distinct color — red for a cancelled
appointment, green for a completed one, and the normal text color for a scheduled one — so I can
tell what happened with an appointment at a glance, without having to read the status word itself.

**Why this priority**: This is the entire feature — a single, small visual change to how status is
already displayed. There is no smaller independently-valuable slice than this.

**Independent Test**: Can be fully tested by opening the Appointments tab with at least one
cancelled, one completed, and one scheduled appointment visible, and confirming each one's status
renders in the color matching its own state.

**Acceptance Scenarios**:

1. **Given** a CANCELLED appointment's row, **When** its status is shown, **Then** only the status
   word itself appears in red — the rest of the row (patient, doctor, date, time) is unaffected.
2. **Given** a COMPLETED appointment's row, **When** its status is shown, **Then** only the status
   word itself appears in green — the rest of the row is unaffected.
3. **Given** a SCHEDULED appointment's row, **When** its status is shown, **Then** the status word
   appears in the application's normal, unchanged text color, same as the rest of the row.
4. **Given** an appointment that was SCHEDULED and is later marked Completed or Cancelled,
   **When** its status is next shown, **Then** its color updates to match its new state, exactly
   as its status text already does today.

---

### Edge Cases

- What happens for a Patient, who cannot mark an appointment Completed or Cancelled? The same
  color-coding still applies — this feature is about how status is displayed to a viewer, not
  about who can change it, so it applies the same way for every role that can view the
  Appointments tab.
- What happens for someone who cannot distinguish red from green? The status word itself
  ("CANCELLED," "COMPLETED," "SCHEDULED") remains fully visible alongside its color — color is a
  supplementary cue on top of the existing text, never the only way to tell statuses apart.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The system MUST display a CANCELLED appointment's status word in red, wherever an
  appointment's status is shown as text — coloring only that word, never the row it's in, and
  never as a background color.
- **FR-002**: The system MUST display a COMPLETED appointment's status word in green, wherever an
  appointment's status is shown as text — coloring only that word, never the row it's in, and
  never as a background color.
- **FR-003**: The system MUST display a SCHEDULED appointment's status word in the application's
  normal, unchanged text color, wherever an appointment's status is shown as text.
- **FR-004**: The status text itself MUST remain visible alongside its color in every case — color
  is never the only way an appointment's status is communicated.
- **FR-005**: This color-coding MUST apply the same way for every role that can view an
  appointment's status (Clinic Admin, Doctor, Patient) — a given status always renders in the same
  color regardless of who is viewing it.
- **FR-006**: This color-coding MUST apply consistently wherever an appointment's status is shown
  as text, throughout the application — not limited to one specific screen — so a future screen
  that displays appointment status automatically follows the same rule without this spec needing
  rework.

### Key Entities

- **Appointment** (existing entity, unchanged): no new data — an appointment's existing status
  (Scheduled, Cancelled, or Completed) simply now determines a display color as well as its
  existing text label.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: 100% of appointment status labels shown anywhere in the application have a color
  matching that appointment's actual state, with only the status word itself colored.
- **SC-002**: A reviewer scanning a screen that lists appointments can correctly pick out every
  cancelled and every completed appointment by color alone, without reading any status text, in a
  single pass.
- **SC-003**: Every appointment's status remains fully identifiable from its text label alone, for
  a reviewer who cannot distinguish the colors used.
- **SC-004**: No row, background, or any element other than the status word itself changes color
  as a result of this feature.

## Assumptions

- Confirmed by checking the codebase (per Clarifications): the Appointments tab's Scheduled and
  Past-appointments tables (feature 010) are the only screens today that display an appointment's
  status as text at all. The home dashboard's appointment cards (features 010/012), the Doctor's
  "My schedule" page (which shows leave, not appointment status), and the leave-conflict dialog
  (which lists conflicting appointments without a status label) show no status text today and are
  unaffected — not because they're out of scope, but because none of them currently has a status
  label for this rule to apply to.
- In practice, since the Scheduled table only ever contains SCHEDULED appointments and the Past-
  appointments table only ever contains CANCELLED/COMPLETED ones, the red/green coloring is what
  becomes visible on the Past-appointments table today, while the Scheduled table's status
  continues to render exactly as it does today.
- Red and green reuse this application's existing error/success color conventions (already used
  for toast confirmations and other status indicators elsewhere in the app) rather than
  introducing new, one-off colors.
- No other behavior of the Appointments tab (sorting, filtering, pagination — feature 013) changes
  — this is a visual-only change to how the existing status text is displayed, and only to that
  text itself, never to a row or background.
