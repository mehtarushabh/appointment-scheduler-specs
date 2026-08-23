# Phase 1 Data Model: Color-Coded Appointment Status

No entity, column, or migration is added or changed by this feature. `Appointment`'s existing
`state` field (`AppointmentState`: `SCHEDULED` | `CANCELLED` | `COMPLETED`) is the only input —
nothing new is computed or stored server-side.

## Derived value: status display class (frontend-only, never persisted)

| Input | Output (`appointmentStatusClass`) | Rendered color |
|---|---|---|
| `SCHEDULED` | `''` (no class) | Application's normal, unchanged text color |
| `CANCELLED` | `'app-status-cancelled'` | Red (`--mat-sys-error`) |
| `COMPLETED` | `'app-status-completed'` | Green (`--app-sys-success`) |

- **Not a new field on `AppointmentResponse`** — this mapping is computed purely on the frontend,
  from the same `state` value the API already returns, at the moment the status is rendered.
- **Applies to the status word only**: the CSS class is bound to a `<span>` wrapping just the
  status text inside the existing table cell, never to the `<td>`/`<tr>`, and never as a
  `background-color` (per the spec's clarification).

## State transitions

None new. `SCHEDULED → CANCELLED` and `SCHEDULED → COMPLETED` continue to happen exactly as they
do today (feature 007); this feature only changes how the *resulting* state is displayed.
