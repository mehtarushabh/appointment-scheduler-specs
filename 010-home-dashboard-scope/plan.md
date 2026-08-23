# Implementation Plan: Home Dashboard Scoping & Appointments Tab Split

**Branch**: `010-home-dashboard-scope` | **Date**: 2026-08-22 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `appointment-scheduler-specs/010-home-dashboard-scope/spec.md`

## Summary

Narrow each role's home dashboard to a genuinely time-scoped preview instead of an arbitrary
"soonest N" count: Clinic Admin and Doctor see only today's still-scheduled appointments under a
new "Today's appointments" heading (dropping their past-appointments table and preview cap
entirely), and Patient sees the next 7 days' worth (dropping the existing 6-item cap). The shared
Appointments tab (used by all three roles) is restructured into two tables — a scheduled-state
table and a "Past appointments" table for cancelled/completed rows — so the fuller picture the home
dashboards no longer show is still available there, with Cancel/Complete actions staying exclusive
to the scheduled table. Technical approach: two small new date-range helpers in the existing
`shared/date-utils.ts` (`isToday`, `isWithinNextDays`), reused by all three home dashboard
components' `computed()` filters; the Appointments tab gains two `computed()` signals
(`scheduledAppointments`, `pastAppointments`) instead of one, each with role-appropriate columns.
No backend, database, or API contract changes — every screen already fetches the full appointment
list it needs today; this feature only changes how that already-fetched data is filtered, split,
and labeled for display.

## Technical Context

**Language/Version**: TypeScript 5.9 in Angular 21 strict mode (frontend only) — no backend
involvement in this feature

**Primary Dependencies**: None new. Reuses existing Angular Material components already in these
screens (`mat-card`, `mat-table`) and the existing `AppointmentService`/`AuthService` injections;
extends the existing `shared/date-utils.ts` module (already used for `toDateOnlyString` and
`compareBySoonest`) with two additional pure functions.

**Storage**: N/A — no data/schema changes; no new or changed API calls (the same
`listClinicAppointments()` / `listMyAppointments()` calls already used by each screen today)

**Testing**: The Angular CLI's existing component/service test runner (vitest). New pure functions
(`isToday`, `isWithinNextDays`) get a dedicated `date-utils.spec.ts` (or an addition to an existing
one, if one already exists) covering the day-boundary and 7-day-window edge cases from spec.md's
Edge Cases section. Each modified component's existing spec is updated to reflect the new
filtering/grouping behavior, replacing assertions that tested the old preview-cap/past-table
behavior being removed.

**Target Platform**: Same as prior features — static assets built via `ng build`, served from
S3/CloudFront; no server process

**Project Type**: web (frontend-only slice of the existing web application; matches Option 2 in
Project Structure below, scoped entirely to `modules/appointment-scheduler-web-ui`)

**Performance Goals**: No feature-specific performance target; filtering an already-fetched,
already-small (per-clinic-per-day, per-doctor-per-day, per-patient-per-week) list client-side is
negligible compared to the existing network fetch.

**Constraints**: Constitution Principle III (component-driven frontend — the two new date helpers
are added once to the existing shared `date-utils.ts` module and reused by all three home
dashboards, rather than each component re-deriving its own "is this today"/"is this within N days"
logic); Principle VI (proportionate simplicity — no new dependency, no backend change, reusing the
exact same service calls and `computed()`-signal pattern every one of these components already
uses); per spec FR-008, the Patient home's 7-day window must be expressed as a single named,
easily-adjustable value (a module-level constant), not inlined magic numbers, so a future
profile-editing feature can replace it with a per-user preference without reworking the filter
itself; "today" MUST be computed the same way `book-appointment.component.ts` already computes it
(local calendar day via `new Date()`/`toDateOnlyString`, not UTC), for consistency across the app.

**Scale/Scope**: Four existing components: `ClinicAdminHomeComponent`, `DoctorHomeComponent`,
`PatientHomeComponent` (all in `modules/appointment-scheduler-web-ui/src/app/home/`), and
`AppointmentsListComponent` (`modules/appointment-scheduler-web-ui/src/app/scheduling/appointments/`)
— plus the shared `shared/date-utils.ts` module. No other screens are affected.

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Principle | Gate | Status |
|---|---|---|
| I. Spec-Driven Development | Spec approved (zero `[NEEDS CLARIFICATION]` markers — every ambiguity had a documented, reasonable default) before this plan; plan precedes implementation | PASS |
| II. Contract-First Backend (Spring Boot) | N/A — this feature makes no backend or API changes; it reuses the exact same existing endpoints/response shapes every affected screen already calls | N/A |
| III. Component-Driven Frontend (Angular) | The two new date-range helpers live once in the existing shared `date-utils.ts`, reused by all four affected components' `computed()` signals; no component re-implements its own date-range logic | PASS |
| IV. Data Integrity & Schema Governance (PostgreSQL) | N/A — no schema or data changes | N/A |
| V. Test-First & Automated Quality Gates | `date-utils`'s two new functions get dedicated tests covering the day-boundary/7-day-window edge cases before/alongside implementation; every modified component's spec is updated to test the new behavior, replacing now-obsolete assertions about the removed preview cap/past table | PASS |
| VI. Simplicity, Naming Clarity & Proportionate Security | No new dependency, no new backend surface, no new entity; the 7-day window is one named constant (FR-008) rather than a magic number, keeping the future "make it configurable" change small and contained | PASS |

No violations identified. Complexity Tracking table below is empty.

**Post-Phase 1 re-check**: Reviewed after Phase 1 design (research.md, quickstart.md) — no new
violations were introduced; the scope stayed frontend-only, no new dependency or backend surface was
added, and the decision to apply the Appointments tab's scheduled/past split uniformly across all
three roles (research.md #4) was reconfirmed as the proportionate choice — one shared template
structure driven by role-scoped column sets, not three divergent implementations.

## Project Structure

### Documentation (this feature)

```text
appointment-scheduler-specs/010-home-dashboard-scope/
├── plan.md              # This file (/speckit-plan command output)
├── research.md          # Phase 0 output (/speckit-plan command)
├── quickstart.md         # Phase 1 output (/speckit-plan command)
└── tasks.md             # Phase 2 output (/speckit-tasks command - NOT created by /speckit-plan)
```

No `data-model.md` and no `contracts/` are produced for this feature: it introduces no entities
(spec.md Key Entities is explicitly N/A) and no new or changed backend API surface — every screen
continues to call the same existing endpoints and only changes how the already-returned data is
filtered and displayed. This matches the precedent set by features 002, 008, and 009, the other
purely frontend-interaction features in this project.

### Source Code (repository root)

```text
modules/appointment-scheduler-web-ui/          # Angular 21 + Angular Material SPA (only module touched)
├── src/
│   └── app/
│       ├── shared/
│       │   ├── date-utils.ts                              # Gains isToday(), isWithinNextDays()
│       │   └── date-utils.spec.ts                          # NEW (or extended, if one already exists)
│       ├── home/
│       │   ├── clinic-admin-home/
│       │   │   ├── clinic-admin-home.component.ts          # "Today's appointments" — drops upcoming/past
│       │   │   │                                           # split + preview cap for a single isToday() filter
│       │   │   ├── clinic-admin-home.component.html        # Drops the past-appointments table entirely
│       │   │   └── clinic-admin-home.component.spec.ts     # Updated for the new filtering behavior
│       │   ├── doctor-home/
│       │   │   ├── doctor-home.component.ts                # Same restructuring as clinic-admin-home
│       │   │   ├── doctor-home.component.html
│       │   │   └── doctor-home.component.spec.ts
│       │   └── patient-home/
│       │       ├── patient-home.component.ts                # Preview cap (6) replaced by isWithinNextDays(7)
│       │       └── patient-home.component.spec.ts
│       └── scheduling/
│           └── appointments/
│               ├── appointments-list.component.ts           # One `appointments` list becomes two computed
│               │                                            # signals: scheduledAppointments / pastAppointments
│               ├── appointments-list.component.html         # Two `<table mat-table>` blocks instead of one
│               └── appointments-list.component.spec.ts      # Updated + extended for the two-table split
└── package.json                          # No change — no new dependency

# No changes to modules/appointment-scheduler-backend for this feature.
```

**Structure Decision**: This feature stays entirely inside the existing
`modules/appointment-scheduler-web-ui` project, touching only the four components identified above
plus the shared date-utils module — no new module, directory, or backend involvement. The date-range
logic is added once, centrally, and reused by every affected component rather than duplicated,
consistent with Constitution Principle III and the precedent already set by `compareBySoonest`/
`toDateOnlyString` in the same shared module.

## Complexity Tracking

*No Constitution Check violations — this table intentionally left empty.*
