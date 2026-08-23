# Phase 0 Research: UI Visual Redesign & Restyling

All items below were decided from the spec, the project constitution, the reference
mockups/HTML, and inspection of the existing `modules/appointment-scheduler-web-ui` codebase —
none require external NEEDS CLARIFICATION follow-up (the three scope-defining questions were
already resolved with the requester directly in spec.md).

## 1. Color palette and typography

- **Decision**: Make no changes to `styles.scss`'s theme definition. The app already runs the
  Azure-primary/Blue-tertiary Material 3 palette and Roboto typography (`@include mat.theme(...)`
  in `src/styles.scss`, established by feature 002-frontend-material-theme) — exactly the two
  choices confirmed with the requester for this feature (spec Assumptions). The reference mockups'
  own blue tones (`#1a65c6`, `#3b82f6`, `#2563eb`, etc.) and mixed fonts (Inter, system-ui) are
  visual reference only and are not carried into the implementation.
- **Rationale**: The requester explicitly chose to keep the existing shared theme rather than
  retune it, and Roboto over the mockups' Inter — both already match what's live today, so this is
  the zero-risk, zero-effort option that also can't violate the existing Stylelint color-drift gate.
- **Alternatives considered**: Retuning the theme's primary/tertiary palettes to the mockups' exact
  blues — rejected per the requester's explicit choice; introducing Inter via a new Google Fonts
  link — rejected per the requester's explicit choice and because it would be a second font loaded
  for no visual benefit once Roboto is confirmed as standard.

## 2. Achieving the mockups' card/section layout without Tailwind

- **Decision**: Compose restyled screens from Angular Material's `MatCardModule` (`mat-card`,
  `mat-card-header`, `mat-card-content`) as the container for onboarding forms, settings sections,
  and list/table panels — matching the mockups' white, bordered/shadowed panels — instead of
  reproducing the mockups' literal `<div class="bg-white ... rounded-lg shadow-sm border ...">`
  Tailwind markup. `MatCardModule` is already part of the installed `@angular/material` package, so
  this adds zero new dependencies. A small set of shared spacing rules (a page-level max-width +
  vertical rhythm, extending the pattern `form { max-width: 480px; margin: 2rem auto; }` already in
  `styles.scss` from feature 002) is added once in `styles.scss` and reused by every restyled
  screen, rather than duplicating spacing values per component.
- **Rationale**: Constitution Principle III requires component-driven, reusable UI; Principle VI
  requires not introducing a second styling system (Tailwind) alongside Angular Material. Angular
  Material's own card primitive achieves the same visual effect (white panel, border/shadow,
  internal padding) the mockups show, using theme-driven elevation/surface tokens instead of
  hardcoded shadow/color values, so it also satisfies the existing Stylelint gate automatically.
- **Alternatives considered**: Introducing Tailwind CSS into the Angular build — rejected outright
  per the spec's explicit instruction that the reference HTML is "reference only" and per
  Constitution Principle VI (would add a second, overlapping styling system); hand-rolled `<div>`
  wrappers with bespoke CSS per screen — rejected as exactly the kind of per-screen one-off styling
  Principle III and the existing Stylelint gate exist to prevent.

## 3. Iconography

- **Decision (superseded from the first planning pass — see note below)**: Use Font Awesome Free as
  the application's icon system, added via `@fortawesome/angular-fontawesome` plus the free icon
  packages it needs (`@fortawesome/fontawesome-svg-core`, `@fortawesome/free-solid-svg-icons`,
  `@fortawesome/free-regular-svg-icons`) — all MIT-licensed, free-tier packages, no Font Awesome Pro
  subscription or key required. Every icon glyph shown in the reference mockups (`fa-solid
  fa-house`, `fa-regular fa-clock`, `fa-solid fa-list`, `fa-solid fa-circle-user`, `fa-solid
  fa-chevron-left`/`-right`, `fa-solid fa-check`, `fa-solid fa-circle-check`, `fa-solid fa-eye`,
  `fa-solid fa-pen-to-square`, `fa-solid fa-location-dot`, `fa-solid fa-circle-plus`, `fa-solid
  fa-angle-left`/`-right`, `fa-solid fa-caret-down`) exists in the free solid/regular icon sets, so
  every mockup icon can be reproduced exactly rather than mapped to an approximate Material Icons
  equivalent. Icons are rendered via the `<fa-icon [icon]="faSomeIcon" />` Angular component (each
  icon imported explicitly per component, matching Angular's tree-shaking and this project's TS
  strict-mode conventions), not raw `<i class="fa-solid ...">` markup, so this stays one consistent,
  typed way of referencing icons across the app rather than string-based CSS classes.
- **Rationale**: The requester explicitly authorized adding Font Awesome Free for this feature,
  which changes the cost/benefit of the original Material-Icons-only decision (research item 3 in
  the first planning pass) — with that constraint lifted, Font Awesome Free gives an exact glyph
  match to every mockup instead of an approximate substitution, at the cost of one additional (but
  small, single-purpose, free/MIT) dependency family. This remains proportionate to Constitution
  Principle VI: it is a single, well-scoped addition (icons only) explicitly authorized by the
  requester, not an unbounded new design system.
- **Alternatives considered**: Angular Material's `MatIconModule` with the Material Icons font
  (the original decision from the first planning pass, already linked in `index.html`, zero new
  dependency) — superseded once the requester explicitly authorized Font Awesome Free, since exact
  visual parity with the mockups' specific glyphs outweighs the marginal dependency cost; using both
  `mat-icon` and Font Awesome side by side — rejected, since mixing two icon systems in one
  application would be inconsistent and harder to maintain than standardizing on one; Font Awesome
  Pro — unnecessary, since every glyph the mockups use is available in the free solid/regular sets;
  raw `<i class="fa-solid ...">` markup copied directly from the reference HTML — rejected in favor
  of the Angular component API for consistency with the project's TypeScript-strict, component-driven
  conventions (Constitution Principle III).

## 4. Top navigation bar treatment

- **Decision**: Change `app-shell.component.html`'s `mat-toolbar` from `color="primary"` (today: a
  solid Azure-colored bar) to the default/unset color (a white/surface-colored bar), and add an
  accent-colored bottom-border indicator on the active nav link — matching every reference mockup,
  all of which show a white top bar with gray inactive links and a blue active-link underline,
  rather than a solid colored bar. The active/inactive link color and the underline both come from
  the theme's existing system tokens (`--mat-sys-primary` / `--mat-sys-on-surface-variant`), not new
  hardcoded colors.
- **Rationale**: This is the one place where every single reference mockup agrees on a treatment
  that differs from what's live today, so it's a deliberate, in-scope restyle rather than an
  incidental mockup detail; achieving it needs no new component, only a change to the existing
  toolbar's color input and a small CSS addition using existing theme tokens for the active-link
  underline.
- **Alternatives considered**: Keeping the solid-primary toolbar and treating the mockups' white
  toolbar as an artifact of the design tool — rejected because all seven mockups are unanimous on
  this treatment, making it a genuine, high-confidence restyle target rather than noise.

## 5. Sort indicators and pagination on table screens (Doctors, Patients, System Admin Clinics)

- **Decision**: Render the sort-direction icons in the doctors-list header and the "Items per
  page" / page-range / prev-next pagination footer on the system-admin clinics dashboard as static
  visual elements matching the mockups' appearance, using `mat-icon` for the arrows/chevrons — but
  do **not** wire in Angular Material's `MatSort` or `MatPaginator` directives/behavior. A repo-wide
  check confirms no `matSort`, `mat-sort-header`, or `mat-paginator` exists anywhere in the codebase
  today: every list (`doctor-list`, `patient-list`, `system-admin-home`) renders its full,
  unsorted `dataSource` in a single `mat-table` with no client- or server-side sorting or paging.
  Wiring real sort/paginate behavior would be new functionality, not a restyle, and is explicitly
  out of scope per spec FR-003 ("no functional behavior MUST change").
- **Rationale**: The spec is unambiguous that this is a presentation-only feature; introducing
  working sort/pagination would silently expand scope into a data-table-features feature that has
  not been specified, has no acceptance criteria of its own, and was not what the requester asked
  for ("no functionality will change"). Rendering the chrome visually keeps parity with the
  mockups' look while a future feature can add the real behavior with its own spec if desired.
- **Alternatives considered**: Wiring up real `MatSort`/`MatPaginator` behavior to fully match the
  mockups functionally — rejected as scope creep beyond a restyle, and flagged here so the
  implementer doesn't infer it from the visual reference; leaving the sort/pagination chrome out
  entirely — rejected because the spec (User Story 2, Acceptance Scenario 1) explicitly calls for
  the visual match on these header/pagination elements.

## 6. Responsive behavior

- **Decision**: Preserve existing responsive behavior (Angular Material components' built-in
  responsive behavior, e.g., `mat-toolbar` wrapping, `mat-table` horizontal scroll) as the baseline;
  verify manually at common breakpoints (mobile ~375px, tablet ~768px, desktop ~1280px+) using the
  browser's device toolbar against the running `ng serve` app, documented as a repeatable step in
  `quickstart.md`. No new responsive-testing tooling is introduced.
- **Rationale**: The reference mockups are fixed-width desktop renders with no mobile/tablet
  variant supplied, so there is nothing to visually match at narrow widths beyond "don't regress
  what already works" (spec Edge Cases); manual verification at a few breakpoints is proportionate
  to a restyle feature per Constitution Principle VI, consistent with how feature 002 verified
  contrast manually rather than adding new automated tooling.
- **Alternatives considered**: Adding an automated visual-regression/responsive-testing tool
  (e.g., Playwright + screenshot diffing) — rejected as disproportionate new tooling for a styling
  feature, matching the precedent set in feature 002-frontend-material-theme's research.md #4.

## 7. Verifying no functional regressions

- **Decision**: For every component whose template changes, update or extend its existing
  `*.component.spec.ts` where it asserts on specific DOM structure that the restyle changes (e.g.,
  selectors querying a specific wrapper element), so the test suite continues to pass and continues
  to prove the same behavior (form submission, list rendering, dialog open/close, navigation) is
  unchanged. No new test framework is introduced; `vitest` (already the project's runner) is used
  throughout.
- **Rationale**: Constitution Principle V requires build/lint/test gates to pass for every change;
  since this feature intentionally changes markup structure (e.g., wrapping content in `mat-card`),
  any spec that brittlely queries old wrapper elements needs a corresponding update, not a behavior
  change — the update is to the test's selectors, not to what it asserts.
- **Alternatives considered**: Skipping test updates and only fixing failures at the end — rejected
  as inconsistent with Principle V's test-first framing; introducing a new snapshot-testing library
  — rejected as unnecessary additional tooling for updating a known, small set of existing specs.
