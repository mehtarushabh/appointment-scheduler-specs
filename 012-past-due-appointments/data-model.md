# Phase 1 Data Model: Past-Due Appointment Alerts

No entity is added, changed, or persisted by this feature. There is exactly one new concept, and
it is a computed condition evaluated entirely on the frontend over data the existing
`AppointmentResponse` shape (`shared/models.ts`, unchanged) already carries.

## Computed condition: "past-due"

| Input (already present on `AppointmentResponse`) | Used how |
|---|---|
| `state` | Must equal `'SCHEDULED'` — a `CANCELLED` or `COMPLETED` appointment is never past-due (FR-002) |
| `date` (`yyyy-MM-dd`) | Must be earlier than today's local calendar date (FR-001) — compared as a plain string, exactly like the existing `isToday`/`isWithinNextDays` helpers already do |

```text
isPastDue(appointment) = appointment.state === 'SCHEDULED' AND appointment.date < today
```

- **Not a new field, not sent by the backend, not stored anywhere.** It is recomputed every time the
  frontend evaluates it (on load, and again after every Complete/Cancel action), so it is always
  consistent with the appointment's current `state`/`date` — there is no cache-invalidation concern.
- **Symmetrical with the existing "today's appointments" condition** (`isToday(date) &&
  state === 'SCHEDULED'`, feature 010) — the two conditions partition a user's SCHEDULED
  appointments into "due today" and "overdue," with future-dated SCHEDULED appointments falling
  into neither (and continuing to appear only in the Appointments tab, as they already do).

## Sort order

Past-due appointments are sorted with the existing `compareBySoonest` comparator (ascending by
`(date, startTime)`), unchanged — see research.md #3 for why this already yields
most-overdue-first (FR-009) without a new comparator.

## State transitions

None new. Marking a past-due appointment Completed or Cancelled uses the exact same
`AppointmentState` transition (`SCHEDULED` → `COMPLETED` or `SCHEDULED` → `CANCELLED`) the
Appointments tab already performs via the same two existing endpoints
(`PATCH /appointments/{id}/complete`, `PATCH /appointments/{id}/cancel}`) — this feature adds a
second place in the UI to trigger that same transition, not a new transition or a new endpoint.
