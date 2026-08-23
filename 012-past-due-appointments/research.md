# Phase 0 Research: Past-Due Appointment Alerts

All items below were decided from the spec (including its two resolved clarifications), the
project constitution, and inspection of the existing frontend codebase — none require external
NEEDS CLARIFICATION follow-up.

## 1. This is a frontend-only feature — no backend or contract change at all

- **Decision**: Implement entirely within `modules/appointment-scheduler-web-ui`. No new endpoint,
  DTO, migration, or service method is added on the backend.
- **Rationale**: `ClinicAdminHomeComponent`/`DoctorHomeComponent` (feature 010) already fetch the
  caller's *entire* appointment list up front — `AppointmentService.listClinicAppointments()` /
  `listMyAppointments()` — and filter it client-side down to "today's SCHEDULED appointments" via a
  computed signal. "Past-due" (SCHEDULED and dated before today) is just a second client-side filter
  over data the component already has in memory; no new data ever needs to come from the server to
  answer "is this appointment past-due?". `AppointmentService.cancelAppointment()` /
  `completeAppointment()` (used today by `AppointmentsListComponent`) are exactly the actions
  FR-007/FR-008 need — they already return the updated `AppointmentResponse`, which is enough to
  remove a row from the past-due view without a refetch.
- **Alternatives considered**: A new `GET /me/appointments/past-due`-style endpoint — rejected as
  unneeded server-side computation and an extra round trip for a condition the client can already
  evaluate from data it has already loaded (Constitution Principle VI: don't add what the feature
  doesn't need).

## 2. `isPastDue()`: one new pure helper alongside the existing date helpers

- **Decision**: Add `isPastDue(dateStr: string): boolean` to `shared/date-utils.ts`, returning
  `dateStr < toDateOnlyString(new Date())` (a plain `yyyy-MM-dd` string comparison, exactly like
  `isToday`/`isWithinNextDays` already do — no `Date` parsing needed for the appointment's own date).
- **Rationale**: Matches this file's existing pattern exactly (`isToday`, `isWithinNextDays`) rather
  than introducing a different date-handling style; keeps the "past the scheduled day" rule
  (calendar date only, per the spec's Assumptions) in one tested, reused place instead of duplicated
  inline filters in two components.
- **Alternatives considered**: Inlining the comparison directly in each home component's `computed()`
  — rejected since the exact same condition is needed in two components (Clinic Admin and Doctor
  homes) and a shared, named, unit-tested helper is clearer than repeating a string comparison twice.

## 3. Sorting: reuse `compareBySoonest` — it already produces "most overdue first" for past dates

- **Decision**: Sort the past-due list with the existing `compareBySoonest` comparator, unchanged.
- **Rationale**: `compareBySoonest` sorts ascending by `(date, startTime)`. For upcoming appointments
  that means soonest-first; applied to a list that is *entirely in the past*, ascending order means
  the oldest (most-overdue) date sorts first — exactly FR-009's "most-overdue-first" requirement,
  with zero new sorting code.
- **Alternatives considered**: A separate `compareByMostOverdue` comparator (i.e., the reverse) —
  rejected once it was confirmed the *existing* ascending comparator already yields the right order
  for a past-only list; adding a second, near-duplicate comparator would be unneeded duplication.

## 4. UI placement and components touched: extend the two existing home components directly

- **Decision**: Add a `pastDueAppointments` computed signal and `cancel()`/`complete()` methods
  directly to `ClinicAdminHomeComponent` and `DoctorHomeComponent` (mirroring
  `AppointmentsListComponent`'s existing `cancel()`/`complete()` implementations), and add a new
  "Overdue appointments" section to each one's template, positioned above the existing "Today's
  appointments" section (per the spec's resolved clarification), rendered only when
  `pastDueAppointments().length > 0`.
- **Rationale**: Both home components already own an `appointments` signal fed by the same service
  calls; the past-due section is naturally a second computed view over that same signal, not a
  reason to introduce a new shared component. Keeping the two role-specific home components as the
  place for this (rather than extracting a shared "overdue section" component) matches how
  feature 010 already left them as separate, small, independently-owned templates rather than
  unifying them — the two dashboards already differ slightly (e.g., Clinic Admin's card shows the
  doctor's name; Doctor's card doesn't), and the past-due card needs the same per-role difference.
- **Alternatives considered**: A new shared `OverdueAppointmentsComponent` used by both — considered,
  but rejected for now as premature extraction for a two-user, near-identical template; if a third
  role-specific dashboard needs this later, extracting a shared component at that point remains easy
  and is exactly the kind of refactor to do when a real third use appears (Constitution Principle
  VI), not before.

## 5. Alert indicator and hover tooltip: `MatTooltipModule` + a Font Awesome warning icon

- **Decision**: Use Angular Material's `MatTooltipModule` (already available via the existing
  `@angular/material` dependency, just not yet imported anywhere in this app) with `matTooltip="This
  appointment is past due, mark as complete or cancelled"` on a `faTriangleExclamation` icon (already
  available via the existing `@fortawesome/free-solid-svg-icons` dependency, following the same
  `<fa-icon [icon]="..." />` component API this app already uses everywhere else, e.g. the sort
  glyphs on list screens).
- **Rationale**: Both are already-installed packages — no new dependency on either side. `matTooltip`
  is the standard, accessible (keyboard-focusable, ARIA-described) way to show hover text in a
  Material app, matching this app's established "use Angular Material's own primitives before
  reaching for something custom" pattern.
- **Alternatives considered**: A plain `title` attribute — rejected as less accessible (no keyboard
  focus support, inconsistent hover-delay/styling versus the rest of the app) and this app has never
  used it elsewhere; a custom-built tooltip component — rejected as unneeded complexity when
  `MatTooltipModule` already does this.

## 6. Reusing `AppointmentsListComponent`'s exact Cancel/Complete pattern

- **Decision**: `cancel()`/`complete()` on each home component call
  `AppointmentService.cancelAppointment(id)` / `completeAppointment(id)`, and on success replace the
  updated appointment in the component's own `appointments` signal (removing it from
  `pastDueAppointments` automatically, since its `state` is no longer `SCHEDULED`) and show a
  `NotificationService` success toast; on failure, show an error toast and leave the appointment in
  place. On error, exactly as `AppointmentsListComponent` already behaves.
- **Rationale**: Identical, already-proven pattern; no new interaction design needed, and FR-008
  ("no page reload") is satisfied by the same signal-update-in-place technique already in production
  use.
- **Alternatives considered**: None — this is a direct application of existing, working code, not a
  design decision with real alternatives.
