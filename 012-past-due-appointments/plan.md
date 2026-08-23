# Implementation Plan: Past-Due Appointment Alerts

**Branch**: `012-past-due-appointments` | **Date**: 2026-08-22 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `appointment-scheduler-specs/012-past-due-appointments/spec.md`

## Summary

Give a Clinic Admin or Doctor a way to notice and resolve appointments that were never finalized:
any of their own SCHEDULED appointments whose date has already passed now appears in a new
"Overdue appointments" section, positioned above the existing "Today's appointments" section on
their dashboard (both resolved via clarification during `/speckit-specify`). Each overdue
appointment shows an alert icon (hover tooltip: "This appointment is past due, mark as complete or
cancelled") plus Complete/Cancel buttons that resolve it in place, live, without a page reload.
Per research.md #1, this ships as a **frontend-only** change: `ClinicAdminHomeComponent`/
`DoctorHomeComponent` already fetch the caller's entire appointment list and filter it client-side
for "today's SCHEDULED appointments" (feature 010) — past-due is just a second client-side filter
over data already in memory, and the Complete/Cancel actions reuse the exact same
`AppointmentService` calls `AppointmentsListComponent` already makes. No backend endpoint, DTO, or
migration is touched.

## Technical Context

**Language/Version**: TypeScript 5.9 in Angular 21 strict mode (frontend only — no backend change
in this feature).

**Primary Dependencies**: Existing `AppointmentService` (`cancelAppointment`/`completeAppointment`/
`listClinicAppointments`/`listMyAppointments`, all already implemented and already used by
`AppointmentsListComponent`), existing `AuthService`/`NotificationService`, and two
already-installed packages not yet used anywhere in this app: Angular Material's
`MatTooltipModule` (part of the existing `@angular/material` dependency) and Font Awesome's
`faTriangleExclamation` icon (part of the existing `@fortawesome/free-solid-svg-icons`
dependency). No new dependency on either side.

**Storage**: N/A — no schema or data change. "Past-due" is a computed condition (SCHEDULED state +
date earlier than today) evaluated over the `Appointment` data the frontend already fetches; it is
never persisted anywhere.

**Testing**: Frontend only — new Vitest cases for `shared/date-utils.spec.ts` (`isPastDue`), and
new/updated Vitest specs for `ClinicAdminHomeComponent`/`DoctorHomeComponent` (past-due section
visibility, sort order, Complete/Cancel wiring, success/error toasts).

**Target Platform**: Same as prior features — Angular frontend via `ng build`, served from
S3/CloudFront; no backend deployment artifact changes in this feature.

**Project Type**: web (only `modules/appointment-scheduler-web-ui` is touched).

**Performance Goals**: No feature-specific target; the past-due filter is a synchronous array scan
over a list the component has already loaded into memory (the same list "today's appointments"
already scans) — negligible added cost.

**Constraints**: Constitution Principle III (component-driven frontend — no component calls
`HttpClient` directly; the two home components dispatch through the existing `AppointmentService`,
exactly as `AppointmentsListComponent` already does; no new state-management pattern introduced).
Principle V (new/changed frontend behavior gets test coverage: the new `isPastDue` helper and both
home components' new past-due section and Complete/Cancel wiring). Principle VI (this is the
simplest design that satisfies the spec — reusing 100% of existing backend/service infrastructure
rather than adding a new endpoint or DTO that the feature doesn't need).

**Scale/Scope**: Two changed components (`ClinicAdminHomeComponent`, `DoctorHomeComponent`) and
their templates/specs, plus one new pure helper function (`isPastDue`) in the existing
`shared/date-utils.ts`. No backend files, no new routes, no new shared components.

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Principle | Gate | Status |
|---|---|---|
| I. Spec-Driven Development | Spec approved (both clarification questions resolved during `/speckit-specify`, zero open markers) before this plan | PASS |
| II. Contract-First Backend (Spring Boot) | N/A for this feature — no new/changed REST endpoint; every action reuses an existing, already-contracted endpoint (`cancelAppointment`/`completeAppointment`/`listClinicAppointments`/`listMyAppointments`) verbatim | PASS |
| III. Component-Driven Frontend (Angular) | `ClinicAdminHomeComponent`/`DoctorHomeComponent` only render/dispatch; all HTTP calls stay in the existing `AppointmentService`, matching the existing split | PASS |
| IV. Data Integrity & Schema Governance (PostgreSQL) | N/A — no schema change; "past-due" is a computed frontend condition, never stored | PASS |
| V. Test-First & Automated Quality Gates | New Vitest coverage for `isPastDue` and both home components' new behavior | PASS |
| VI. Simplicity, Naming Clarity & Proportionate Security | Ships entirely by reusing existing endpoints/services/comparators (research.md #1/#3/#6) — no new backend surface, no new shared component, no new dependency | PASS |

No violations identified. Complexity Tracking table below is empty.

**Post-Phase 1 re-check**: Reviewed after Phase 1 design (data-model.md, quickstart.md) — no new
violations. Confirmed no `contracts/` artifact is needed for this feature (research.md #1): the
frontend introduces no new or changed HTTP call, so there is no new API surface to contract.

## Project Structure

### Documentation (this feature)

```text
appointment-scheduler-specs/012-past-due-appointments/
├── plan.md              # This file (/speckit-plan command output)
├── research.md          # Phase 0 output (/speckit-plan command)
├── data-model.md         # Phase 1 output (/speckit-plan command)
├── quickstart.md         # Phase 1 output (/speckit-plan command)
└── tasks.md              # Phase 2 output (/speckit-tasks command - NOT created by /speckit-plan)
```

No `contracts/` directory for this feature — there is no new or changed API surface (research.md
#1, Constitution Check row II above).

### Source Code (repository root)

```text
modules/appointment-scheduler-web-ui/          # Angular 21 + Angular Material
├── src/app/
│   ├── shared/
│   │   ├── date-utils.ts                      # CHANGED — new isPastDue(dateStr) helper
│   │   └── date-utils.spec.ts                 # CHANGED — new test cases for isPastDue
│   └── home/
│       ├── clinic-admin-home/
│       │   ├── clinic-admin-home.component.ts       # CHANGED — pastDueAppointments computed
│       │   │                                        # signal + cancel()/complete() methods
│       │   ├── clinic-admin-home.component.html      # CHANGED — new "Overdue appointments"
│       │   │                                        # section, alert icon + tooltip + actions
│       │   └── clinic-admin-home.component.spec.ts    # CHANGED — new tests
│       └── doctor-home/
│           ├── doctor-home.component.ts             # CHANGED — same shape as clinic-admin-home
│           ├── doctor-home.component.html            # CHANGED — same shape as clinic-admin-home
│           └── doctor-home.component.spec.ts          # CHANGED — new tests
```

`modules/appointment-scheduler-backend/` is not touched by this feature at all.

**Structure Decision**: Frontend-only change, contained to the two existing role-specific home
components plus one shared date helper — no new component, service, route, or backend file
(research.md #1, #4).

## Complexity Tracking

*No Constitution Check violations — this table intentionally left empty.*
