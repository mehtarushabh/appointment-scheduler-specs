# Implementation Plan: Clickable Row Hover Affordance & Leave Button Placement

**Branch**: `018-clickable-row-affordance` | **Date**: 2026-08-24 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `appointment-scheduler-specs/018-clickable-row-affordance/spec.md`

## Summary

Two small, independent frontend-only fixes, confirmed by inspecting every table component in the
codebase (research.md) rather than guessing scope. (1) A new shared CSS class,
`.app-clickable-row`, applied to the row element in the four components whose rows already expand
on click today (`patient-list`, `doctor-patient-list`, `doctor-list`, `system-admin-home`'s
Registered Clinics table) — none of the four have any hover styling today, so this closes a
systemic gap in one place rather than four, and is the concrete implementation of the rule
Constitution Principle III just gained for exactly this purpose (v1.6.0). (2) A two-line,
component-scoped CSS addition to `doctor-schedule.component.scss` so its existing
`.app-page-header` markup (heading + "Add leave" button) actually gets the flex/right-aligned
layout every other screen using that same shared class already gets — the shared rule doesn't
match here today because of a selector-scoping mismatch specific to this one screen's DOM shape
(research.md #1), not a missing feature. No backend change, no new dependency, no new component.

## Technical Context

**Language/Version**: TypeScript 5.9 in Angular 21 strict mode — unchanged; this feature touches
only the frontend.

**Primary Dependencies**: None — no new dependency. Reuses this app's existing "Feature 008: shared
layout conventions" pattern in `styles.scss` (the same file `.app-page`/`.app-page-header`/
`.app-field-row` already live in) for the new `.app-clickable-row` class.

**Storage**: N/A — no schema change, no backend involvement of any kind.

**Testing**: Frontend only. `patient-list.component.spec.ts`, `doctor-patient-list.component.spec.ts`,
`doctor-list.component.spec.ts`, and `system-admin-home.component.spec.ts` each gain one assertion
that their clickable row carries the new `app-clickable-row` class. No test changes for
`doctor-schedule.component` (a style-only change) or `clinic-settings.component` (unchanged).
Real cursor rendering and real flexbox layout are verified manually via `quickstart.md`, per this
project's Testing Standards (research.md #4) — not through jsdom-based component tests, which
don't run a real layout engine.

**Target Platform**: Unchanged — Angular frontend via `ng build`, served from S3/CloudFront.

**Project Type**: web, frontend-only for this feature (`modules/appointment-scheduler-web-ui`; no
change anywhere in `modules/appointment-scheduler-backend`).

**Performance Goals**: No feature-specific target — a CSS class and a two-line style addition have
no measurable performance impact.

**Constraints**: Principle III (v1.6.0) — the new "a clickable row must show a pointer/hand cursor
on hover" rule is what this feature directly implements, via one reusable shared class rather than
four duplicated component-local rules; no new color is introduced (Principle III's existing color
rule is not implicated — `cursor` is not a color property); no new icon library or dependency.
Principle VI — the header-placement fix stays a minimal, component-scoped two-line addition
precisely because a broader shared-selector change was found (research.md #1) to have a real,
avoidable side effect (double padding on `clinic-settings`) — proportionate scope, not the
simplest-looking option that would have quietly regressed another screen.

**Scale/Scope**: 4 template files gain one CSS class each (4 clickable-row components' `<tr
mat-row>`, no `.ts` changes); 1 new rule in the shared `styles.scss`; 1 component-scoped style
addition (`doctor-schedule.component.scss`, currently empty). Zero backend files. Zero new files
other than this feature's own `appointment-scheduler-specs/018-clickable-row-affordance/` documents.

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Principle | Gate | Status |
|---|---|---|
| I. Spec-Driven Development | Spec approved, zero unresolved `[NEEDS CLARIFICATION]` markers; `research.md` cites the precedent it builds on and explains, with evidence (not assumption), why the more sweeping alternative fix for the header-placement bug was rejected; this plan explicitly justifies (below) why `data-model.md` and `contracts/` are not produced, rather than silently omitting them | PASS |
| II. Contract-First Backend (Spring Boot) | Not applicable — no backend endpoint is added, changed, or removed by this feature | PASS (N/A) |
| III. Component-Driven Frontend (Angular) | Implements the constitution's own newly-added clickable-row-cursor rule (v1.6.0) via one reusable shared class, not four duplicated ones; the header-placement fix is scoped to the one component that needs it, confirmed by inspection not to affect any other screen (research.md #1, #2); no new color, no new icon library | PASS |
| IV. Data Integrity & Schema Governance (PostgreSQL) | Not applicable — no schema change of any kind | PASS (N/A) |
| V. Test-First & Automated Quality Gates | Each of the four affected components' existing specs gains a class-presence assertion (the meaningfully unit-testable part of this change); the visual/layout outcome is covered by `quickstart.md`'s manual verification, per this project's own Testing Standards for concerns a jsdom test environment can't observe | PASS |
| VI. Simplicity, Naming Clarity & Proportionate Security | A single shared class over four duplicated rules (research.md #3); a two-line component-scoped style over a broader shared-selector change that research showed would double-pad an unrelated screen (research.md #1) — the smaller, more targeted fix was chosen specifically because the "simpler-looking" broad fix had a real, confirmed side effect, not despite it | PASS |

No violations identified. Complexity Tracking table below is intentionally empty.

**Post-Phase 1 re-check**: Reviewed after Phase 1 design (`quickstart.md`) — no new violations;
nothing in Phase 1 introduced scope beyond what this table already covers.

## Project Structure

### Documentation (this feature)

```text
appointment-scheduler-specs/018-clickable-row-affordance/
├── plan.md              # This file (/speckit-plan command output)
├── research.md          # Phase 0 output (/speckit-plan command)
├── quickstart.md         # Phase 1 output (/speckit-plan command)
└── tasks.md             # Phase 2 output (/speckit-tasks command - NOT created by /speckit-plan)
```

**`data-model.md` and `contracts/` are intentionally not produced** (Constitution Principle I:
state explicitly rather than silently omit). This feature introduces no entity, field, state
transition, or API contract of any kind — every change is a CSS class or a template attribute on
already-existing markup. There is nothing for either artifact to document.

### Source Code (repository root)

```text
modules/appointment-scheduler-web-ui/           # Angular 21 + Angular Material — the only module touched
├── src/
│   ├── styles.scss                         # CHANGED — +.app-clickable-row { cursor: pointer; }
│   │                                        # alongside the existing Feature 008 shared layout rules
│   └── app/
│       ├── onboarding/patient-onboarding/
│       │   ├── patient-list.component.html       # CHANGED — <tr mat-row> gains class="app-clickable-row"
│       │   └── patient-list.component.spec.ts     # CHANGED — +class-presence assertion
│       ├── doctor/patients/
│       │   ├── doctor-patient-list.component.html      # CHANGED, same as above
│       │   └── doctor-patient-list.component.spec.ts   # CHANGED, same as above
│       ├── onboarding/doctor-onboarding/
│       │   ├── doctor-list.component.html         # CHANGED, same as above
│       │   └── doctor-list.component.spec.ts       # CHANGED, same as above
│       ├── home/system-admin-home/
│       │   ├── system-admin-home.component.html   # CHANGED — Registered Clinics table's <tr mat-row>
│       │   │                                       # gains class="app-clickable-row" (this feature only
│       │   │                                       # touches the row that already has click behavior today)
│       │   └── system-admin-home.component.spec.ts # CHANGED, same as above
│       └── scheduling/doctor-schedule/
│           └── doctor-schedule.component.scss     # CHANGED — .app-page-header gains display: flex;
│                                                   # align-items: center; justify-content: space-between;
│                                                   # (component-scoped; currently empty apart from a
│                                                   # comment — research.md #1). No .ts or .html change;
│                                                   # the markup already has the right shape.
└── package.json                            # No change — no new dependency
```

**Structure Decision**: No new component, service, or module. Every change is either a class added
to already-existing template markup, one new rule in the app's existing shared stylesheet, or a
two-line addition to one component's existing (empty) stylesheet. This is the smallest possible
footprint that satisfies spec.md's FR-001 through FR-008.

## Complexity Tracking

*No Constitution Check violations — this table intentionally left empty.*
