# Implementation Plan: Select All in Multi-Select Dropdowns

**Branch**: `025-select-all-dropdowns` | **Date**: 2026-08-26 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `appointment-scheduler-specs/025-select-all-dropdowns/spec.md`

## Summary

A single "select all" checkbox is added inside `MultiSelectFilterComponent`'s dropdown panel,
next to its existing type-to-search box — the one reusable multi-select control the whole
application has today, already backing both the Appointments page's Doctor and Patient filters
(research.md #1, verified by reading the actual source). The checkbox toggles between selecting
every currently search-visible option and clearing them, shows an indeterminate state when only
some are selected, and never touches a selection that a search term happens to be hiding
(spec.md FR-003). No backend change, no new component, no new route — purely an addition to one
existing, already-shared piece of frontend state/template.

## Technical Context

**Language/Version**: TypeScript 5.9 in Angular 21 strict mode.

**Primary Dependencies**: `MatCheckboxModule` (Angular Material — already a project dependency,
just not yet imported into this one component).

**Storage**: N/A — no persisted data; selection state is already in-memory, component-owned
(`MultiSelectFilterComponent`'s existing `selectedIds` signal), unchanged by this feature.

**Testing**: Extend `multi-select-filter.component.spec.ts` with coverage for: selecting all
visible options from none/some selected; clearing all when every visible option is already
selected; a search-narrowed "select all" leaving an already-selected-but-now-hidden option
untouched; the indeterminate/checked/unchecked display state in each case; no "select all"
control at all when there are zero options (spec.md FR-004, already true today via the existing
empty-state branch — a regression check, not new behavior). No backend tests — this feature makes
no backend change.

**Target Platform**: Same as every other frontend feature — Angular frontend via `ng build`,
served from S3/CloudFront.

**Project Type**: web, frontend-only (`modules/appointment-scheduler-web-ui` only —
`modules/appointment-scheduler-backend` is untouched by this feature).

**Performance Goals**: N/A — no new network call, no new data volume; operates on whatever option
list the dropdown already holds in memory.

**Constraints**: Constitution Principle III (`MultiSelectFilterComponent` stays one
self-contained, independently-saved... independently-*testable* panel — no new component
introduced; the "select all" checkbox follows the exact click/keydown-propagation-stopped pattern
the existing search `<input>` already establishes inside this same panel, rather than inventing a
second pattern). Principle VI (implemented once, in the one shared component, rather than
duplicated per dropdown — satisfies spec.md's "all other dropdowns... today and any added later"
structurally, per research.md #1, without a generic plugin/config system nobody asked for).

**Scale/Scope**: One component changed (`MultiSelectFilterComponent`): 1 new template checkbox, 2
new small methods (toggle + a visible-selection-state check), 1 new Material module import. Its
existing 2 consumers (Doctor filter, Patient filter on the Appointments page) require no changes
of their own — they only ever listened to `selectionChange`, which is unaffected in shape. No
other file changes.

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Principle | Gate | Status |
|---|---|---|
| I. Spec-Driven Development | Spec approved, zero open `[NEEDS CLARIFICATION]` markers; this plan explicitly states contracts/data-model.md don't apply and why, rather than silently omitting them (Principle I's own requirement) | PASS |
| II. Contract-First Backend (Spring Boot) | N/A — this feature makes no backend change; no endpoint added, changed, or called differently | PASS (N/A) |
| III. Component-Driven Frontend (Angular) | `MultiSelectFilterComponent` remains one self-contained, independently-testable component; the new control reuses the existing in-panel-non-option-with-stopped-propagation pattern the search box already established, rather than a second, different mechanism | PASS |
| IV. Data Integrity & Schema Governance (PostgreSQL) | N/A — no schema change, no persisted data of any kind touched by this feature | PASS (N/A) |
| V. Test-First & Automated Quality Gates | New coverage for select/clear-all, the search-scoping guarantee (FR-003), and the indeterminate display state, added to the component's existing spec file | PASS |
| VI. Simplicity, Naming Clarity & Proportionate Security | One control, in the one place it's needed, reused everywhere by construction (research.md #1) — no generic "selectable dropdown" abstraction built for a second, third, fourth consumer that doesn't exist yet | PASS |

No violations identified. Complexity Tracking table below is empty.

**Post-Phase 1 re-check**: Reviewed after Phase 1 design (data-model.md, quickstart.md — no
contracts/ directory, see below) — no new violations. Confirmed (research.md #1) that
`MultiSelectFilterComponent` truly has only the two Appointments-page consumers today, so this
plan's "no other file changes" claim in Scale/Scope is accurate, not assumed.

## Project Structure

### Documentation (this feature)

```text
appointment-scheduler-specs/025-select-all-dropdowns/
├── plan.md              # This file (/speckit-plan command output)
├── research.md          # Phase 0 output (/speckit-plan command)
├── data-model.md         # Phase 1 output — states plainly that no entities apply
└── tasks.md              # Phase 2 output (/speckit-tasks command - NOT created by /speckit-plan)
```

`contracts/` and `quickstart.md` are intentionally not produced for this feature:
`contracts/` doesn't apply — no backend endpoint is added or changed, and this is a pure
UI-behavior change internal to one Angular component, not an interface this or any other system
integrates against. A `quickstart.md`-style validation guide is folded directly into this plan's
Testing section and spec.md's own Acceptance Scenarios instead of a separate file, proportionate
to a single-component, frontend-only change with no server to start, no migration to run, and no
multi-service setup to document (Constitution Principle VI) — spec.md's five Acceptance Scenarios
already are the runnable validation guide.

### Source Code (repository root)

```text
modules/appointment-scheduler-web-ui/           # Angular 21 + Angular Material
└── src/app/scheduling/appointments/multi-select-filter/
    ├── multi-select-filter.component.ts        # CHANGED — toggleSelectAll(), allVisibleSelected()/someVisibleSelected(), MatCheckboxModule import
    ├── multi-select-filter.component.html       # CHANGED — new checkbox row inside the panel, alongside the existing search box
    └── multi-select-filter.component.spec.ts    # CHANGED — new coverage per Testing above
```

**Structure Decision**: The smallest possible footprint for this feature's actual scope — one
existing component, three of its own files, nothing else. No new component, no new route, no
backend involvement.

## Complexity Tracking

*No Constitution Check violations — this table intentionally left empty.*
