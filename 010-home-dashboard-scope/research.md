# Phase 0 Research: Home Dashboard Scoping & Appointments Tab Split

All items below were decided from the spec, the project constitution, and inspection of the
existing `modules/appointment-scheduler-web-ui` codebase — none require external NEEDS
CLARIFICATION follow-up (the spec itself carried zero clarification markers).

## 1. Computing "today" and the 7-day window

- **Decision**: Add two small pure functions to the existing `shared/date-utils.ts` (which already
  exports `toDateOnlyString(date: Date)` and `compareBySoonest`):
  - `isToday(dateStr: string): boolean` — compares against `toDateOnlyString(new Date())`.
  - `isWithinNextDays(dateStr: string, days: number): boolean` — computes today's and the window's
    end date via `toDateOnlyString`, then does a plain string comparison (`dateStr >= todayStr &&
    dateStr <= endStr`), since `date` fields are always `yyyy-MM-dd` and that format sorts correctly
    lexicographically — no `Date` parsing of the appointment's own date string is needed.
- **Rationale**: `book-appointment.component.ts`'s `dateFilter` already computes "today" the same
  way (`new Date()`, zeroed time, local calendar day) for its calendar's date-disabling logic —
  reusing that exact convention keeps "today" meaning the same thing everywhere in the app, per this
  plan's Technical Context constraint. Centralizing both functions in the already-established shared
  date-utils module (rather than duplicating a day-boundary calculation in three separate home
  dashboard components) is a direct application of Constitution Principle III.
- **Alternatives considered**: Computing each dashboard's own "is today" check inline via `new
  Date().toDateString() === new Date(appointment.date).toDateString()` — rejected as needless
  per-component duplication of logic the shared module should own once; using a date library (e.g.
  `date-fns`) — rejected as an unnecessary new dependency for two straightforward string
  comparisons, matching Principle VI.

## 2. Removing the existing preview caps

- **Decision**: Delete `UPCOMING_PREVIEW_LIMIT`/`.slice(0, N)` entirely from
  `ClinicAdminHomeComponent` and `DoctorHomeComponent` (replaced by the `isToday` filter alone), and
  replace `PatientHomeComponent`'s `UPCOMING_PREVIEW_LIMIT = 6` constant and its `.slice(0, 6)` call
  with `isWithinNextDays(a.date, PATIENT_HOME_WINDOW_DAYS)` (`PATIENT_HOME_WINDOW_DAYS = 7`), with no
  additional count-based cap layered on top.
- **Rationale**: The previous caps existed specifically because "soonest N" was an unbounded,
  count-based preview with no natural stopping point on its own (a clinic/doctor/patient could have
  hundreds of future appointments). Once the bounding mechanism becomes a calendar window (a single
  day, or 7 days), the result set is naturally small by construction — a count-based cap layered on
  top would just be redundant complexity the feature no longer needs (Constitution Principle VI).
- **Alternatives considered**: Keeping both the date-window filter and a count cap "just in case" —
  rejected as unnecessary defensive complexity; if a specific clinic's single day ever turns out to
  need one in practice, that's straightforward to add later with a concrete number to justify it,
  rather than guessing one now.

## 3. Home dashboards drop their past-appointments table entirely

- **Decision**: `ClinicAdminHomeComponent` and `DoctorHomeComponent` currently render an
  upcoming-cards grid plus a past-appointments `mat-table` below it (mirroring
  `PatientHomeComponent`'s pre-existing shape). Per spec FR-002/FR-003 ("we will only show
  appointments scheduled during that day"), both home dashboards are simplified to a single
  `computed()` (today's still-scheduled appointments) with no second/past section at all — the exact
  same shape `PatientHomeComponent` was already changed to in a prior fix once its own past table was
  found to be out of place on a "Welcome back" screen.
- **Rationale**: Consistent with the precedent already established for `PatientHomeComponent`
  (past/completed appointments belong on the Appointments tab, not a home dashboard preview); the
  spec explicitly scopes each home dashboard to "only" today's (or, for Patient, this week's)
  scheduled appointments, with everything else explicitly relocated to the Appointments tab (User
  Stories 1 and 3, and the Edge Cases section).
- **Alternatives considered**: Keeping a small "here's what happened today" past section on the
  Clinic Admin/Doctor dashboards — rejected; not requested by the spec, and would reintroduce the
  exact inconsistency (a dashboard mixing "what's coming up" with "what already happened") the
  Patient home's own past-table removal already fixed.

## 4. Splitting the shared Appointments tab into two tables, uniformly across roles

- **Decision**: `AppointmentsListComponent` (shared by Clinic Admin, Doctor, and Patient) gains two
  `computed()` signals — `scheduledAppointments` (state `SCHEDULED`) and `pastAppointments` (state
  `CANCELLED`/`COMPLETED`) — both derived from the existing `sortedAppointments`, rendered as two
  separate `<table mat-table>` blocks, the second under an explicit "Past appointments" heading. The
  split applies the same way regardless of role: a Patient's own Appointments tab gets the same two
  tables as Clinic Admin/Doctor, just with the same already-role-scoped column set (no "Patient"
  column, no "Actions" column) applied to both tables.
- **Rationale**: The spec's own Assumptions section confirms this uniformity was the intended scope
  (not just Clinic Admin/Doctor, despite the feature description's examples focusing on those two
  roles) — the Appointments tab is one shared screen/component today, and giving it two divergent
  shapes per role would be a real inconsistency with no upside, contrary to Constitution Principle
  III's "one explicit pattern" preference. The scheduled table keeps the existing Cancel/Complete
  actions (already gated to Clinic Admin/Doctor and to `SCHEDULED` rows via the existing
  `canManage()`); the past table simply omits the "actions" column from its own column list, since
  nothing there is ever manageable.
- **Alternatives considered**: Two entirely separate components (one for the "scheduled" table, one
  for "past") — rejected as needless duplication of the existing role-detection/column-selection
  logic already in `AppointmentsListComponent`; keeping a single flat table with a client-side
  "state" filter/toggle control instead of two always-visible tables — rejected because the spec
  explicitly describes two tables, one above the other, not a togglable single view.

## 5. Live-updating between the two tables on cancel/complete (FR-006)

- **Decision**: No change needed to `cancel()`/`complete()`'s existing `replace()` logic — it already
  updates the underlying `appointments` signal in place via `.map(...)`, and since
  `scheduledAppointments`/`pastAppointments` are both `computed()` from that same signal (via
  `sortedAppointments`), they automatically re-derive and a just-cancelled/completed row moves from
  one table to the other on the next change-detection cycle with zero additional wiring.
- **Rationale**: This is a direct, "for free" consequence of the existing signal-based architecture
  — confirming it explicitly here so the plan doesn't understate it as separate implementation work,
  and so a reviewer can see why FR-006 needs no bespoke code, matching Constitution Principle VI
  (don't add complexity/wiring a feature doesn't actually need).
- **Alternatives considered**: None — this was verified as already-correct behavior from the
  existing code structure, not a design choice requiring alternatives.
