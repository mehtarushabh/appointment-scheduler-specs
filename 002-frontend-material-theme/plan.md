# Implementation Plan: Consistent Material Design Theme Across the Web App

**Branch**: `002-frontend-material-theme` | **Date**: 2026-08-19 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `appointment-scheduler-specs/002-frontend-material-theme/spec.md`

## Summary

Ensure every screen of the appointment scheduler web app draws its colors, typography, and
component styling from a single, centrally defined Angular Material theme, and stays that way as
new screens are added. Technical approach: keep the existing Material 3 theme already defined once
in `modules/appointment-scheduler-web-ui/src/styles.scss` (Azure primary / Blue tertiary system
palettes) as the sole theme source; close the one styling gap found during research (unstyled
plaintext error messages) by using the theme's system-level error color token; and add a narrowly
scoped Stylelint rule that fails CI if a hardcoded color is introduced anywhere in the frontend
going forward, so conformance is mechanically enforced rather than left to convention. No backend,
database, or API changes are involved.

## Technical Context

**Language/Version**: TypeScript 5.x in Angular strict mode (frontend only, Angular 21) — no
backend involvement in this feature

**Primary Dependencies**: Angular Material 21 (Material 3 `mat.theme()` Sass mixin and
system-level CSS custom properties, already in place); Stylelint (new dev dependency — the
style-drift guard from research.md #3)

**Storage**: N/A — no data/schema changes

**Testing**: The Angular CLI's existing component/service test runner (vitest, per
`package.json`) is unaffected by this feature (no component behavior changes); the new Stylelint
check (research.md #3) is this feature's automated quality gate, run via a new npm script and wired
into the same lint/build gate the constitution requires for every PR; contrast/interaction-state
verification is a manual, repeatable check documented in `quickstart.md` (research.md #4)

**Target Platform**: Same as feature 001 — static assets built via `ng build`, served from
S3/CloudFront; no server process

**Project Type**: web (frontend-only slice of the existing web application; matches Option 2 in
Project Structure below, scoped to the `modules/appointment-scheduler-web-ui` side only)

**Performance Goals**: No feature-specific performance target; theming and the added lint step
must not measurably affect build time or runtime responsiveness

**Constraints**: Constitution Principle III (single, explicit, application-wide styling pattern —
no ad hoc per-component styling); Principle VI (proportionate simplicity — the smallest addition
that mechanically enforces the requirement, not a full design-system tooling suite); WCAG 2.1 AA
color contrast (spec FR-004, SC-002); single fixed light theme, no dark mode (spec Assumptions)

**Scale/Scope**: All existing web-ui screens from feature 001 (login, clinic onboarding + list,
doctor onboarding + list, patient onboarding + list, my-clinics, clinic-admin onboarding, change
password) plus the shared `address-form` component, and every screen added to this application
going forward

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Principle | Gate | Status |
|---|---|---|
| I. Spec-Driven Development | Spec approved (no open `[NEEDS CLARIFICATION]`) before this plan; plan precedes implementation | PASS |
| II. Contract-First Backend (Spring Boot) | N/A — this feature makes no backend or API changes | N/A |
| III. Component-Driven Frontend (Angular) | Theme stays defined in exactly one place (`styles.scss`) and applies application-wide; screens remain built from standard Angular Material components with no per-screen styling divergence; the one non-Material element found (plain error text) is brought into the same shared theme rather than styled ad hoc | PASS |
| IV. Data Integrity & Schema Governance (PostgreSQL) | N/A — no schema or data changes | N/A |
| V. Test-First & Automated Quality Gates | New Stylelint rule (research.md #3) is written before the conformance fix, must fail on the intentionally-introduced-then-reverted violation in `quickstart.md` Scenario 2, then pass after the fix — this is this feature's automated gate; existing component tests are unaffected since no component behavior changes | PASS |
| VI. Simplicity, Naming Clarity & Proportionate Security | Reuses the existing Material 3 theme as-is (no new theming system); adds exactly one narrowly scoped dev dependency (Stylelint) proportionate to "prevent hardcoded colors," not a full design-token/a11y-testing pipeline (research.md #3–#4 explicitly reject the heavier alternatives) | PASS |

No violations identified. Complexity Tracking table below is empty.

**Post-Phase 1 re-check**: The table above reflects the design as finalized in `research.md` and
`quickstart.md` (no `data-model.md`/`contracts/` — see Project Structure below for why). Re-reviewed
after Phase 1 — no new violations were introduced; the scope stayed frontend-only and the single new
dev dependency (Stylelint) remains the only addition beyond feature 001's stack.

## Project Structure

### Documentation (this feature)

```text
appointment-scheduler-specs/002-frontend-material-theme/
├── plan.md              # This file (/speckit-plan command output)
├── research.md          # Phase 0 output (/speckit-plan command)
├── quickstart.md        # Phase 1 output (/speckit-plan command)
└── tasks.md             # Phase 2 output (/speckit-tasks command - NOT created by /speckit-plan)
```

No `data-model.md` and no `contracts/` are produced for this feature: it introduces no entities
(spec.md has no Key Entities section — it is a pure UI-styling/non-functional feature) and no new
or changed API surface (no backend involvement at all, per Technical Context above).

### Source Code (repository root)

```text
modules/appointment-scheduler-web-ui/          # Angular 21 + Angular Material SPA (only module touched)
├── src/
│   ├── styles.scss                # Existing single source of theme truth — no structural change,
│   │                               # kept exactly as-is per research.md #1
│   ├── app/
│   │   ├── core/                  # Existing — no changes anticipated
│   │   ├── onboarding/*/*.component.html
│   │   │                          # Existing screens — the plain `<p role="alert">` error text
│   │   │                          # found in research.md #2 gets a theme-driven error style
│   │   └── shared/                # Existing shared building blocks (e.g., address-form)
│   └── ...
├── .stylelintrc.json (or stylelint.config.js)   # NEW — the style-drift guard (research.md #3)
└── package.json                    # NEW npm script to run the Stylelint check

# No changes to modules/appointment-scheduler-backend for this feature.
```

**Structure Decision**: This feature stays entirely inside the existing
`modules/appointment-scheduler-web-ui` project from feature 001 — no new module, directory, or
backend involvement. The only structural addition is a Stylelint configuration file and its npm
script at the web-ui project root (research.md #3); every other change is an edit to existing
component templates to remove the one styling gap identified in research.md #2. This keeps the
change proportionate to a styling-consistency feature per Constitution Principle VI, rather than
introducing a new frontend module or design-system package for what is fundamentally a conformance
and guard-rail effort on top of an already-largely-conformant codebase.

## Complexity Tracking

*No Constitution Check violations — this table intentionally left empty.*
