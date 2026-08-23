# Phase 0 Research: Consistent Material Design Theme Across the Web App

All items below were decided from the spec, the project constitution, and inspection of the
existing `modules/appointment-scheduler-web-ui` codebase (built in feature 001) — none require
external NEEDS CLARIFICATION follow-up.

## 1. Which theme to standardize on

- **Decision**: Keep the Material 3 theme already defined in
  `modules/appointment-scheduler-web-ui/src/styles.scss` — a single `@include mat.theme(...)`
  applied to `html`, composed from Angular Material's built-in Azure (primary) and Blue (tertiary)
  system palettes, Roboto typography, and density `0`. This is the one and only theme source for
  the whole application.
- **Rationale**: Confirmed directly with the requester during specification (spec.md Assumptions).
  It is already Material 3 (the current generation of Angular Material theming, not the legacy M2
  approach), already wired application-wide via a single `html`-level mixin, and switching to one
  of Angular Material's bundled prebuilt CSS files (`azure-blue.css`, `cyan-orange.css`,
  `magenta-violet.css`, `rose-red.css`, or a legacy M2 file) would replace a working, centrally
  defined theme with a less flexible, harder-to-customize static stylesheet for no benefit.
- **Alternatives considered**: Angular Material's bundled prebuilt CSS themes (both M3 and legacy
  M2 families, enumerated above) — rejected per the requester's explicit choice; a fully custom
  from-scratch palette — rejected as unnecessary, since Azure/Blue already satisfies the brand
  intent and Constitution Principle VI favors not introducing new complexity beyond what the
  feature needs.

## 2. Current conformance baseline

- **Decision**: Treat the codebase as already close to conformant, not needing a large remediation
  effort. A search of `modules/appointment-scheduler-web-ui/src` for hardcoded hex/RGB colors or
  inline `color:`/`background:` declarations found none — every existing screen (login, clinic/
  doctor/patient onboarding forms and lists, change password, my-clinics) is built entirely from
  standard Angular Material components (`mat-form-field`, `matInput`, `mat-flat-button`,
  `mat-datepicker`, etc.), which inherit the shared theme automatically with zero screen-specific
  styling. Only two stylesheet files exist in the project at all: the global `src/styles.scss` and
  an effectively-empty `src/app/app.scss`.
- **Rationale**: This changes the shape of the work from "find and fix inconsistent screens" to
  "confirm and guard" — the main remaining gaps are (a) unstyled plaintext elements that stand
  outside Material's component set, and (b) the lack of any automated check to keep it this way as
  new screens are added.
- **Finding requiring attention**: Several onboarding form components render submission errors as
  a bare `<p role="alert">{{ message }}</p>` (e.g.,
  `clinic-onboarding-form.component.html`) with no theme-driven styling, so error text currently
  renders in the browser's default text color rather than the shared theme's error color. This is
  the concrete gap FR-005/FR-006 need to close.
- **Alternatives considered**: A full manual re-skin of every component — rejected as unnecessary
  given the baseline is already clean; the actual gap is narrow and targeted.

## 3. Guarding against future drift (FR-002, FR-003, SC-001, SC-003)

- **Decision**: Add a Stylelint configuration to `modules/appointment-scheduler-web-ui` (a single
  new dev dependency, `stylelint` + a small ruleset disallowing hardcoded hex/`rgb()`/named colors
  in component styles and inline `style`/`styleUrl` blocks) wired into the frontend's lint/build
  gate, so any future one-off color declaration fails CI rather than silently drifting from the
  shared theme.
- **Rationale**: Constitution Principle V requires an automated quality gate for new frontend
  behavior, and the Development Workflow section requires PRs to pass a lint gate; today the
  frontend has no lint configuration at all (`.eslintrc*`/`eslint.config.*`/`.stylelintrc*` are all
  absent from the project, confirmed by search). A narrowly scoped Stylelint rule is the smallest
  addition that makes "no hardcoded colors" mechanically enforced rather than a convention people
  can forget, consistent with Principle VI's "proportionate, not more than the feature needs."
- **Alternatives considered**: A custom Angular ESLint rule — more code to maintain for the same
  outcome; relying on code review alone — rejected because it is exactly the kind of drift a human
  reviewer is likely to miss and an automated gate is designed to catch; a full design-system
  linting suite (e.g., Stylelint + design-token plugins) — rejected as more than this feature's
  narrow scope needs.

## 4. Verifying WCAG 2.1 AA contrast (FR-004, SC-002)

- **Decision**: Verify contrast manually per screen using Chrome DevTools' built-in Lighthouse
  accessibility audit (or the Elements panel's contrast checker) against the running `ng serve`
  app, documented as a repeatable step in `quickstart.md`. No new automated a11y-testing dependency
  (e.g., axe-core, Playwright) is introduced by this feature.
- **Rationale**: Angular Material's M3 system palettes (including Azure and Blue) are generated to
  meet Material Design's own accessible-contrast tonal relationships by construction, so the
  primary risk is the one custom deviation found in research item 2 (unstyled error text), not the
  theme itself. Chrome DevTools already ships with every developer's browser and needs no new
  tooling or dependency, matching Principle VI; introducing a full automated accessibility-testing
  pipeline (axe-core/Playwright, neither of which exist in this project's `devDependencies` today)
  would be materially more tooling than a styling-consistency feature needs, and can be revisited
  later if the project adds end-to-end testing for other reasons.
- **Alternatives considered**: axe-core/Playwright automated contrast testing — rejected for now as
  disproportionate new tooling; `@angular/cdk/a11y` (already a dependency) — provides focus/live
  announcement utilities but not a contrast-checking API, so it doesn't apply here.

## 5. Consistent interaction states (FR-005)

- **Decision**: Rely on Angular Material's built-in, theme-driven handling of hover, focus,
  disabled, and (for form fields) invalid/error states for every component that is a genuine
  Angular Material component (buttons, form fields, inputs, datepicker) — no custom state styling
  is written per screen. The one exception found (plain `<p role="alert">` error text, research
  item 2) is brought into the theme by styling it with Material's system-level error color token
  (`var(--mat-sys-error)`) rather than inventing a new error-color convention.
- **Rationale**: Material components already implement these states consistently as part of the
  M3 theme (ripple/focus indicators, disabled opacity, `mat-form-field` invalid styling) the moment
  a component participates in the shared theme; duplicating that logic per screen would violate
  Constitution Principle III (single, explicit pattern, no ad hoc per-component behavior) and
  Principle VI (avoid unneeded complexity).
- **Alternatives considered**: Introducing a shared custom directive/component to standardize error
  message rendering — worth considering if more inconsistencies are found during implementation,
  but not required by the single gap identified here; a plain CSS class using a hardcoded red would
  reintroduce the exact drift this feature exists to prevent.
