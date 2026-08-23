# Implementation Plan: Color-Coded Appointment Status

**Branch**: `014-appointment-status-colors` | **Date**: 2026-08-23 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `appointment-scheduler-specs/014-appointment-status-colors/spec.md`

## Summary

Color an appointment's status word to match its state wherever it's shown as text: red for
CANCELLED, green for COMPLETED, the application's normal unchanged text color for SCHEDULED — only
the word itself, never its row or a background (resolved via clarification). Per research.md #1,
this is a **frontend-only, purely visual** change: the backend already returns `state` exactly as
it does today. A codebase check (Assumptions, research.md) confirms `AppointmentsListComponent`'s
two tables (Scheduled, Past appointments — feature 010) are the only screens currently displaying
an appointment's status as text at all, so that is where the concrete change lands today — built as
a small, shared, reusable helper (`shared/appointment-status-utils.ts`) plus two shared CSS classes
reusing this app's existing error/success color tokens, so a future screen that adds a status label
inherits the same rule for free (FR-006).

## Technical Context

**Language/Version**: TypeScript 5.9 in Angular 21 strict mode (frontend only — no backend change
in this feature).

**Primary Dependencies**: None new. Reuses the existing `AppointmentState` type (`shared/models.ts`)
and two existing CSS custom properties already defined in `styles.scss`
(`--mat-sys-error`, `--app-sys-success`).

**Storage**: N/A — no schema, data, or API change. `state` is already returned by every endpoint
that already returns an `AppointmentResponse`.

**Testing**: Frontend only — new `shared/appointment-status-utils.spec.ts` (all three states), and
new cases in the existing `appointments-list.component.spec.ts` asserting the rendered status
cell's class in both tables.

**Target Platform**: Same as prior features — Angular frontend via `ng build`, served from
S3/CloudFront; no backend deployment artifact changes in this feature.

**Project Type**: web (only `modules/appointment-scheduler-web-ui` is touched).

**Performance Goals**: No feature-specific target — a static class-name lookup per already-rendered
cell, negligible.

**Constraints**: Constitution Principle III (component-driven frontend — the color-class logic
lives in a shared, pure, testable helper, not inline template conditionals or duplicated
per-component logic). Principle V (new/changed frontend behavior gets test coverage: the new
helper and the two tables' rendered status class). Principle VI (reuses existing color tokens and
this app's existing `shared/*-utils.ts` convention rather than introducing new tokens, a new
directive/pipe, or component-scoped duplication — sized exactly to what FR-006 asks for).

**Scale/Scope**: One new shared helper file + spec (`shared/appointment-status-utils.ts`/`.spec.ts`),
two new CSS classes in the existing `styles.scss`, one changed component (`AppointmentsListComponent`'s
`.ts` gains one import/exposed reference; its `.html` changes its two existing status cells) and its
spec. No backend file, no new component, no new route, no schema migration.

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Principle | Gate | Status |
|---|---|---|
| I. Spec-Driven Development | Spec approved (both clarifications resolved, zero open markers) before this plan | PASS |
| II. Contract-First Backend (Spring Boot) | N/A — no new/changed REST endpoint or DTO; `state` is already part of the existing `AppointmentResponse` contract | PASS |
| III. Component-Driven Frontend (Angular) | Color logic lives in a shared, pure helper function, not inline in the component or template; `AppointmentsListComponent` only renders/dispatches, matching the existing split | PASS |
| IV. Data Integrity & Schema Governance (PostgreSQL) | N/A — no schema change; nothing new is stored | PASS |
| V. Test-First & Automated Quality Gates | New Vitest coverage for `appointmentStatusClass` and for both tables' rendered status class | PASS |
| VI. Simplicity, Naming Clarity & Proportionate Security | Reuses existing `--mat-sys-error`/`--app-sys-success` tokens and this app's existing `shared/*-utils.ts` pattern — no new tokens, no new directive/pipe, no component-scoped duplication (research.md #2/#3) | PASS |

No violations identified. Complexity Tracking table below is empty.

**Post-Phase 1 re-check**: Reviewed after Phase 1 design (data-model.md, quickstart.md) — no new
violations. Confirmed no `contracts/` artifact is needed for this feature (research.md #1): there
is no new or changed HTTP call, so there is no new API surface to contract.

## Project Structure

### Documentation (this feature)

```text
appointment-scheduler-specs/014-appointment-status-colors/
├── plan.md              # This file (/speckit-plan command output)
├── research.md          # Phase 0 output (/speckit-plan command)
├── data-model.md         # Phase 1 output (/speckit-plan command)
├── quickstart.md         # Phase 1 output (/speckit-plan command)
└── tasks.md             # Phase 2 output (/speckit-tasks command - NOT created by /speckit-plan)
```

No `contracts/` directory for this feature — there is no new or changed API surface (research.md
#1, Constitution Check row II above).

### Source Code (repository root)

```text
modules/appointment-scheduler-web-ui/          # Angular 21 + Angular Material
├── src/
│   ├── styles.scss                            # CHANGED — gains .app-status-cancelled/.app-status-completed
│   └── app/
│       ├── shared/
│       │   ├── appointment-status-utils.ts     # NEW — appointmentStatusClass(state) helper
│       │   └── appointment-status-utils.spec.ts # NEW — covers all three states
│       └── scheduling/appointments/
│           ├── appointments-list.component.ts       # CHANGED — imports/exposes appointmentStatusClass
│           ├── appointments-list.component.html      # CHANGED — both status cells gain a [class]-bound <span>
│           └── appointments-list.component.spec.ts   # CHANGED — new cases for rendered status class
```

`modules/appointment-scheduler-backend/` is not touched by this feature at all.

**Structure Decision**: Frontend-only, minimal-footprint change — one new shared helper (plus its
own test), two new shared CSS classes, and a small, contained edit to the one existing component
that currently shows appointment status as text (research.md #1-#4).

## Complexity Tracking

*No Constitution Check violations — this table intentionally left empty.*
