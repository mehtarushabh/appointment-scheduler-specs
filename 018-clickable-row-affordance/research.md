# Phase 0 Research: Clickable Row Hover Affordance & Leave Button Placement

All items below were decided from the spec, the project constitution (including the new rule
Principle III just gained for this exact feature, constitution v1.6.0), and direct inspection of
every table component in the existing frontend codebase — none require external NEEDS
CLARIFICATION follow-up.

## 1. The "Add leave" placement bug: a CSS selector that doesn't match this screen's header structure

- **Decision**: `doctor-schedule.component.html` already uses the shared `.app-page-header` class
  (`<div class="app-page">` → `<div class="app-page-header"><h1>My schedule</h1><button>Add
  leave</button></div>`) — the exact same markup shape every other list screen (Doctors, Patients,
  Appointments, System Admin home) already uses to put a heading and its primary action on one
  line. The fix is a small, component-scoped CSS addition to `doctor-schedule.component.scss`
  (currently empty apart from a comment) giving `.app-page-header` `display: flex; align-items:
  center; justify-content: space-between;` — nothing else, and nothing added to the shared
  `styles.scss` rule.
- **Rationale**: The shared rule is `.mat-mdc-card > .app-page-header` (styles.scss) — scoped to
  match only when `.app-page-header` is a direct child of a `mat-card`. `doctor-schedule`'s header
  is a direct child of `.app-page` instead (there is no single overarching card for it to sit
  inside — the screen has two separate cards, "Upcoming leave" and "Past leave," neither of which
  the header conceptually belongs to), so the shared rule never matches and the `<div>` falls back
  to default block layout — heading and button stack vertically. Broadening the shared selector to
  also match `.app-page-header` under `.app-page` was considered and rejected (research.md #2):
  `clinic-settings.component.html`'s own header has the identical `.app-page > .app-page-header`
  shape, and the shared rule's existing padding (`padding: 1.5rem 1rem 0`) was deliberately *not*
  applied there already, per its own comment, because `.app-page` already provides its own side
  padding — broadening the selector would double that padding on `clinic-settings` to fix a layout
  problem it doesn't have (its header has no button, so it was never broken). A component-scoped
  addition fixes exactly the one screen that needs it, with zero risk to any other screen, and
  needs no padding rule of its own since `.app-page`'s existing padding already applies here too.
- **Alternatives considered**: Broadening the shared `.mat-mdc-card > .app-page-header` selector to
  also match `.app-page > .app-page-header` — rejected for the double-padding regression on
  `clinic-settings` explained above. Restructuring `doctor-schedule.component.html` to wrap its
  header in a `mat-card` so the existing shared rule matches unchanged — rejected as a bigger,
  more invasive markup change (introducing a card with no real content purpose, purely to satisfy
  a CSS selector) for a fix that's simpler done as a two-line component-scoped style.

## 2. `clinic-settings.component.html`'s header stays untouched — confirmed, not just assumed

- **Decision**: No change to `clinic-settings.component.html`, `clinic-settings.component.scss`,
  or the shared `.mat-mdc-card > .app-page-header` rule in `styles.scss`.
- **Rationale**: Direct inspection confirms `clinic-settings.component.html`'s header
  (`.app-page > .app-page-header > h1`, no button) already renders correctly as-is — a single
  child in a block-level `<div>` looks identical whether or not that `<div>` is `display: flex`.
  It has no placement problem to fix, and per decision #1 above, must not gain the shared rule's
  padding as a side effect of fixing `doctor-schedule`.
- **Alternatives considered**: None — this is a confirmation, not a new decision.

## 3. A single shared `.app-clickable-row` class, applied per-component, drives the hover cursor

- **Decision**: Add one new rule to the shared `styles.scss` (alongside its other "Feature 008:
  shared layout conventions" rules): `.app-clickable-row { cursor: pointer; }`. Apply the class to
  the `<tr mat-row>` element in the four components whose rows already have their own click
  behavior today: `patient-list.component.html`, `doctor-patient-list.component.html`,
  `doctor-list.component.html`, `system-admin-home.component.html` (Registered Clinics table).
  Nothing changes in any of these components' TypeScript — only their template's row element gains
  one class.
- **Rationale**: All four components already use the identical row-expansion pattern (`<tr
  mat-row *matRowDef="let row; columns: displayedColumns" (click)="toggle(row)">`) with no styling
  of their own — three of the four don't even have a populated `.scss` file yet. A single shared
  class, defined once, is both the direct application of this app's established "Feature 008"
  convention for reusable cross-screen layout rules (`.app-page`, `.app-page-header`,
  `.app-field-row`, etc. — all in the same file for the same reason) and the constitution's own
  newly-added rule (v1.6.0, Principle III) that this exact pattern must be followed going forward —
  a component-local `cursor: pointer` repeated four times would be the kind of duplicated styling
  Constitution Principle VI's simplicity guidance and this project's Frontend/UI Standards already
  argue against, and would leave a fifth future clickable table to rediscover the same rule from
  scratch instead of reusing it.
- **Alternatives considered**: A `cursor: pointer` rule added independently to each of the four
  components' own stylesheets — rejected as unnecessary duplication of an identical rule with no
  per-component variation, for a cross-cutting concern this app already has an established shared-
  class convention for. A CSS attribute-selector approach that infers "clickable" from the presence
  of a `(click)` binding — not possible; Angular event bindings are not renderable as DOM attributes
  CSS can select on, so an explicit class is the only mechanism.

## 4. Test coverage: unit tests confirm markup, not rendered layout; quickstart confirms the visual outcome

- **Decision**: Each of the four components' existing specs gains one assertion that its row
  element carries the `app-clickable-row` class. No new assertion is added for the "Add leave"
  button's on-screen position. `quickstart.md` covers the actual visual outcome for both parts of
  this feature (cursor-on-hover, button-beside-heading) as manual, browser-based checks.
- **Rationale**: This project's Testing Standards already establish that "manual, repeatable
  browser-based verification remains an acceptable, deliberate substitute for automated tooling on
  concerns like color contrast or responsive layout" — real flexbox layout and actual cursor
  rendering are exactly this kind of concern, and are not meaningfully observable through the
  jsdom-based component tests this app already uses (no real layout engine runs there). A class-
  presence assertion is the one part of this feature that *is* meaningfully unit-testable (it
  confirms the template change was actually made), so it's the one added; the rest is verified
  the way this project already verifies layout-only changes.
- **Alternatives considered**: Asserting computed `getComputedStyle(...).cursor` or element
  bounding-box positions in the component specs — rejected as unreliable in a jsdom test
  environment, which does not perform real CSS layout/rendering, consistent with why this
  project's Testing Standards call out manual verification for exactly this class of concern.
