# Phase 0 Research: Color-Coded Appointment Status

All items below were decided from the spec (including its resolved clarifications), the project
constitution, and inspection of the existing frontend codebase — none require external NEEDS
CLARIFICATION follow-up.

## 1. This is a frontend-only, visual change — no backend or contract change at all

- **Decision**: Implement entirely within `modules/appointment-scheduler-web-ui`. The backend
  already returns each appointment's `state` (`SCHEDULED`/`CANCELLED`/`COMPLETED`) exactly as it
  does today; nothing about the API, a DTO, or the database changes.
- **Rationale**: This feature is purely about how an already-delivered value is *displayed* — the
  spec's own FR-001–FR-003 are about color, not data. There is nothing for a contract, migration,
  or new endpoint to do here (Constitution Principle VI: don't add what the feature doesn't need).
- **Alternatives considered**: None — there is no plausible backend-side design for a purely
  visual requirement.

## 2. A small, shared, reusable helper — not component-private logic

- **Decision**: Add `shared/appointment-status-utils.ts`, exporting one pure function:
  `appointmentStatusClass(state: AppointmentState): string`, returning `'app-status-cancelled'`
  for `CANCELLED`, `'app-status-completed'` for `COMPLETED`, and `''` (no class — inherits the
  normal, unchanged text color) for `SCHEDULED`.
- **Rationale**: FR-006 explicitly frames this as a standing rule ("wherever an appointment's
  status is shown as text, throughout the application"), not a one-off tweak to
  `AppointmentsListComponent`. This app already has an established precedent for exactly this
  shape of need — small, pure, shared, unit-tested helpers living in `shared/*-utils.ts`
  (`shared/date-utils.ts`, used by five different components across features 010–013) — so a
  future screen that adds a status label reuses this one function instead of re-implementing the
  same three-way mapping, directly satisfying FR-006 without any rework.
- **Alternatives considered**: A private method on `AppointmentsListComponent` — rejected as the
  narrower choice that would need duplicating (or extracting later) the moment a second screen
  ever needs it, which is exactly the rework FR-006 asks to avoid; a structural directive or pipe
  — rejected as more machinery than a three-way string mapping needs (Constitution Principle VI).

## 3. Two new CSS classes in the shared `styles.scss`, reusing existing color tokens

- **Decision**: Add `.app-status-cancelled { color: var(--mat-sys-error); }` and
  `.app-status-completed { color: var(--app-sys-success); }` to `styles.scss` (not scoped to
  `appointments-list.component.scss`), applied via `[class]="appointmentStatusClass(appointment.state)"`
  on the existing `<td>`'s text (not the `<tr>`, and never as a `background-color`) in both of
  `AppointmentsListComponent`'s two tables — the only place in the app that currently renders an
  appointment's status as text (Assumptions).
- **Rationale**: `--mat-sys-error` (already used for `[role='alert']` text and the feature 012
  overdue-alert icon) and `--app-sys-success` (already used for feature 004's success toasts) are
  exactly the semantic red/green tokens this feature needs — reusing them avoids introducing new,
  one-off colors and keeps stylelint's `color-no-hex`/disallowed-value-list rules satisfied without
  a new custom property. Defining the two classes in the shared stylesheet (rather than the one
  component that happens to use them today) directly serves FR-006's "wherever… throughout the
  application" framing: a future screen just applies the same class name, no new CSS needed.
- **Alternatives considered**: New, purpose-built custom properties (e.g.
  `--app-status-cancelled-color`) — rejected as unneeded duplication of tokens that already carry
  the exact same semantic meaning (error/success) this feature needs; coloring the `<tr>` or a
  cell background — explicitly rejected by the spec's own clarification (only the status word
  itself is colored).

## 4. Applying the class: `[class]` binding on the status cell's text, in both tables

- **Decision**: Both `matColumnDef="state"` blocks in `appointments-list.component.html` (one per
  table) change from `<td mat-cell *matCellDef="let appointment">{{ appointment.state }}</td>` to
  `<td mat-cell *matCellDef="let appointment"><span [class]="appointmentStatusClass(appointment.state)">{{ appointment.state }}</span></td>`
  — introducing a `<span>` so the class colors only the status word, never the `<td>`/`<tr>` (which
  Angular Material also uses for its own row styling/hover states).
- **Rationale**: A direct, minimal edit to the two existing status cells — no new component, no
  new column, no change to sorting/filtering/paging (feature 013) or to any other column.
- **Alternatives considered**: Binding the class directly to the `<td>` — rejected because
  `mat-cell`/`mat-row` already carry Material's own classes and layout responsibilities; introducing
  a plain `<span>` scoped to just the text keeps the color change contained to exactly the word,
  matching the spec's explicit "never the row" clarification.

## 5. Testing: a unit-tested pure function, plus template assertions in the existing component spec

- **Decision**: New `shared/appointment-status-utils.spec.ts` covering all three states. Existing
  `appointments-list.component.spec.ts` gains cases asserting the rendered status cell carries the
  right class for a CANCELLED, a COMPLETED, and a SCHEDULED row, in both tables.
- **Rationale**: Matches Constitution Principle V (new/changed behavior gets test coverage) and
  this project's established convention of unit-testing shared `*-utils.ts` helpers directly
  (`date-utils.spec.ts`) rather than only exercising them indirectly through a component.
- **Alternatives considered**: None — this is a direct application of the existing testing
  convention.
