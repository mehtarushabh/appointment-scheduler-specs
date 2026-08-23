# Feature Specification: Past-Due Appointment Alerts

**Feature Branch**: `012-past-due-appointments`

**Created**: 2026-08-22

**Status**: Draft

**Input**: User description: "If an appointment is past the scheduled day and is not marked as completed or cancelled. Then on the dashboard, this appointment must appear and an alert mark should appear beside it. On hover it should show \"This appointment is past due, mark as complete or cancelled\" There should be complete and cancel buttons beside it."

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Staff clears appointments that were never finalized (Priority: P1)

As a Clinic Admin or Doctor, I want any appointment whose scheduled date has already passed without being marked Completed or Cancelled to show up clearly flagged on my dashboard, so I can resolve it immediately without having to search the full Appointments list for it.

**Why this priority**: This is the entire feature — a single alerting/resolution mechanism for appointments that fell through the cracks. There is no smaller independently-valuable slice than this.

**Independent Test**: Can be fully tested by leaving a SCHEDULED appointment's date in the past (never marking it Completed or Cancelled), opening the affected role's dashboard, and confirming the appointment appears there with an alert indicator, a tooltip explaining why, and working Complete/Cancel buttons that resolve it on the spot.

**Acceptance Scenarios**:

1. **Given** a SCHEDULED appointment whose date is earlier than today, **When** the affected role opens their dashboard, **Then** that appointment appears on the dashboard with a visible alert indicator beside it, even though its date isn't today.
2. **Given** a past-due appointment shown on the dashboard, **When** the user hovers over its alert indicator, **Then** a tooltip reading "This appointment is past due, mark as complete or cancelled" appears.
3. **Given** a past-due appointment shown on the dashboard, **When** the user selects its Complete action, **Then** the appointment is marked Completed and immediately stops appearing as past-due, without a page reload.
4. **Given** a past-due appointment shown on the dashboard, **When** the user selects its Cancel action, **Then** the appointment is marked Cancelled and immediately stops appearing as past-due, without a page reload.
5. **Given** an appointment scheduled for today, **When** the dashboard loads, **Then** it is not treated as past-due and shows no alert indicator — today hasn't finished yet.
6. **Given** no past-due appointments exist for the current user, **When** the dashboard loads, **Then** the dashboard looks exactly as it did before this feature, with no empty alert section shown.

---

### Edge Cases

- What happens when an appointment has been past-due for a long time (weeks or months)? It continues to appear, unchanged, until someone marks it Completed or Cancelled — there is no automatic expiry or dismissal.
- What happens when several past-due appointments exist at once? All of them appear; the most overdue (oldest date) is shown first, since it is the most urgent to resolve.
- What happens for a Patient's dashboard? Nothing changes — a Patient cannot mark an appointment Completed or Cancelled today, so this feature does not add anything to the Patient dashboard.
- What happens immediately after resolving a past-due appointment, if it was the only one? The alert/section for past-due appointments disappears from the dashboard until another appointment becomes past-due.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The system MUST treat a SCHEDULED appointment as "past-due" once its scheduled date is earlier than the current date; an appointment scheduled for today or later is never past-due.
- **FR-002**: The system MUST stop treating an appointment as past-due the moment it is marked Completed or Cancelled.
- **FR-003**: The Clinic Admin dashboard and the Doctor dashboard MUST each show every one of that user's own past-due appointments, in addition to whatever the dashboard already shows, even though a past-due appointment's date is not today.
- **FR-004**: Past-due appointments MUST appear in their own "Overdue appointments" section, positioned above the existing "Today's appointments" section, rather than being merged into it — so the most urgent, unresolved items are the first thing the user sees. This section MUST be omitted entirely when the user has no past-due appointments (Edge Cases).
- **FR-005**: Each past-due appointment shown on the dashboard MUST display a visible alert indicator beside it.
- **FR-006**: Hovering over a past-due appointment's alert indicator MUST display the tooltip text "This appointment is past due, mark as complete or cancelled".
- **FR-007**: Each past-due appointment shown on the dashboard MUST offer a Complete action and a Cancel action, usable directly from the dashboard without navigating elsewhere.
- **FR-008**: Selecting a past-due appointment's Complete or Cancel action MUST update its state immediately and remove it from the past-due view without requiring the page to be reloaded.
- **FR-009**: Most-overdue-first MUST be the sort order whenever more than one past-due appointment is shown at once.

### Key Entities

- **Appointment** (existing entity, unchanged in shape): "Past-due" is not a new stored value — it is a computed condition (state is still SCHEDULED, and its date is earlier than today) evaluated wherever the dashboard needs to decide what to show and how to flag it.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: 100% of a user's own SCHEDULED appointments whose date has passed are visible on their dashboard the moment it loads, with no manual searching in the Appointments list required.
- **SC-002**: A user can resolve (mark Completed or Cancelled) a past-due appointment in a single action, directly from the dashboard.
- **SC-003**: A resolved past-due appointment stops appearing in the past-due view within the same page view — no reload needed to confirm the resolution took effect.
- **SC-004**: 100% of past-due appointments are visually distinguishable from same-day appointments via the alert indicator, and every reviewer can explain what it means after hovering over it once.

## Assumptions

- Marking a past-due appointment Completed or Cancelled from the dashboard uses the exact same state transition already available from the Appointments list — this feature only adds a second place to trigger it, not a new business rule about what completing or cancelling means.
- Only roles that already have permission to mark an appointment Completed or Cancelled today are affected by this feature; a Patient's dashboard is unaffected, since a Patient cannot take either action.
- "Past the scheduled day" is judged by calendar date alone, not time of day — consistent with how "today's appointments" is already defined elsewhere in this application. An appointment becomes past-due starting the day after its scheduled date.
- No email or other notification is introduced by this feature — the alert is a visual dashboard indicator only, seen the next time the affected user opens their dashboard.
- The full Appointments list (Scheduled/Past appointments tables) is unaffected by this feature — a past-due appointment continues to show there today, unflagged, exactly as it does now; this feature only changes what appears on the dashboard.
