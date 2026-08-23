# Implementation Plan: UI Visual Redesign & Restyling

**Branch**: `008-ui-visual-redesign` | **Date**: 2026-08-21 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `appointment-scheduler-specs/008-ui-visual-redesign/spec.md`

## Summary

Re-skin every screen of the appointment scheduler web app to match the layout, spacing, and
component treatment shown in the supplied reference mockups (login, clinic onboarding, clinic
settings, doctors list, patients list, schedule appointment, system admin clinics dashboard), then
extend that same visual language to every other existing screen that has no mockup. Technical
approach: keep the application's existing Angular Material theme exactly as-is (Azure/Blue Material
3 palette, Roboto typography — both already the case in `styles.scss`, so no theme-file changes are
needed for color or font); re-template each screen using additional, already-available Angular
Material building blocks (`mat-card` for section/page containers, consistent spacing utility
classes) instead of reproducing the mockups' Tailwind markup; render iconography using Font Awesome
Free (`@fortawesome/angular-fontawesome` + the free solid/regular icon packages — explicitly
authorized by the requester), matching the exact glyphs shown in the mockups rather than an
approximate Material Icons substitute; adjust the shared toolbar from a solid-primary-color bar to
a white/surface bar with an accent-colored active-link indicator, matching every mockup's nav
treatment; and render the sort and pagination chrome shown on the three table screens as static
visual affordances only, since no sorting or pagination logic exists today and adding real behavior
would be a functional change out of this feature's scope. No backend, database, or API changes are
involved; Font Awesome Free is the one new npm dependency this feature adds (Roboto is already
linked in `index.html`).

## Technical Context

**Language/Version**: TypeScript 5.9 in Angular 21 strict mode (frontend only) — no backend
involvement in this feature

**Primary Dependencies**: Angular Material 21 — reusing components already in the project
(`mat-toolbar`, `mat-form-field`, `mat-table`, `mat-calendar`, `mat-button-toggle`, `mat-checkbox`,
`mat-datepicker`) plus `MatCardModule`, an Angular Material building block the project has available
but does not yet use in templates (for card/section containers matching the mockups). Font Awesome
Free (`@fortawesome/angular-fontawesome`, `@fortawesome/fontawesome-svg-core`,
`@fortawesome/free-solid-svg-icons`, `@fortawesome/free-regular-svg-icons`) is added as the
application's icon system, explicitly authorized by the requester, matching the exact glyphs the
mockups show (research.md #3) — this is the one new npm dependency family this feature introduces.

**Storage**: N/A — no data/schema changes

**Testing**: The Angular CLI's existing component test runner (vitest, per `package.json`) —
existing component specs that assert on template structure (e.g., `doctor-list.component.spec.ts`,
`clinic-settings.component.spec.ts`) are updated to match the restyled markup where they query for
specific elements; the existing Stylelint gate (feature 002-frontend-material-theme) continues to
fail the build on any hardcoded hex/rgb/hsl color, so all new styling must use the theme's
`--mat-sys-*` custom properties; manual, repeatable side-by-side visual comparison against the
reference mockups (documented in `quickstart.md`) is the primary verification method — no visual
regression tooling is introduced.

**Target Platform**: Same as prior features — static assets built via `ng build`, served from
S3/CloudFront; no server process

**Project Type**: web (frontend-only slice of the existing web application; matches Option 2 in
Project Structure below, scoped entirely to `modules/appointment-scheduler-web-ui`)

**Performance Goals**: No feature-specific performance target; the restyle must not measurably
affect build time or runtime responsiveness

**Constraints**: Constitution Principle III (component-driven frontend — restyle by composing
existing/available Angular Material components plus the one authorized Font Awesome icon
dependency, no new state-management pattern, no component directly manipulating global state);
Principle VI (proportionate simplicity — reuse already-available Material building blocks and the
existing theme rather than introducing a new CSS framework or design system; the one new icon-only
dependency is scoped narrowly and requester-authorized); the existing Stylelint color gate (feature
002-frontend-material-theme) MUST continue to pass, meaning no hardcoded colors anywhere; the
reference HTML's Tailwind markup is not introduced into the codebase (spec Assumptions); per spec
FR-003, no functional behavior changes — critically, the sort-indicator icons and pagination
footers shown in the doctors-list, patients-list, and system-admin-dashboard mockups have **no
corresponding functionality in the app today** (no `MatSort`/`MatPaginator` wiring exists anywhere),
so this feature renders them as static visual chrome only and explicitly does **not** wire in real
sorting or pagination behavior; existing responsive layout behavior MUST be preserved (spec Edge
Cases).

**Scale/Scope**: All existing web-ui screens — the shared `app-shell` (toolbar/nav); `core/login`,
`core/change-password`; every `onboarding/*` screen (clinic onboarding, clinic-admin onboarding,
clinic settings, doctor onboarding + doctor list + add-doctor dialog, patient onboarding + patient
list + add-patient dialog + my-clinics); every `home/*` dashboard (system-admin, clinic-admin,
doctor, patient); every `scheduling/*` screen (book-appointment, appointments list, doctor schedule
+ add-leave dialog); and the shared `shared/address-form` and `shared/notification` building blocks.

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Principle | Gate | Status |
|---|---|---|
| I. Spec-Driven Development | Spec approved (all `[NEEDS CLARIFICATION]` markers resolved with the requester) before this plan; plan precedes implementation | PASS |
| II. Contract-First Backend (Spring Boot) | N/A — this feature makes no backend or API changes | N/A |
| III. Component-Driven Frontend (Angular) | Restyle is composed from Angular Material components (existing usage plus `MatCardModule`, already available in the installed `@angular/material` package) and Font Awesome's Angular component API (`<fa-icon>`, typed per-icon imports — not raw CSS classes), keeping icon usage consistent with the project's component-driven, TS-strict conventions; no component takes on new `HttpClient` calls or state-management responsibility; shared spacing/layout conventions are added once (styles.scss / a small shared layout pattern) rather than duplicated per screen | PASS |
| IV. Data Integrity & Schema Governance (PostgreSQL) | N/A — no schema or data changes | N/A |
| V. Test-First & Automated Quality Gates | Existing component specs are updated alongside each template change (test-first for the template-structure assertions that change); the existing Stylelint gate (no hardcoded colors) continues to run unmodified as this feature's automated style-drift guard; no component behavior changes, so no new business-logic tests are required | PASS |
| VI. Simplicity, Naming Clarity & Proportionate Security | Reuses the existing Material 3 theme and existing/available Material components rather than introducing a new design system or CSS framework; the one new dependency (Font Awesome Free, for iconography) is a single, narrowly scoped, free/MIT-licensed addition explicitly authorized by the requester to reproduce the mockups' exact glyphs — not an open-ended new design system; explicitly avoids adding real sort/pagination functionality that isn't in scope, keeping the change proportionate to "restyle," not "add data-table features" | PASS |

No violations identified. Complexity Tracking table below is empty — the Font Awesome Free addition
is a deliberate, requester-authorized, narrowly scoped dependency (icons only), not a principle
violation requiring justification.

**Post-Phase 1 re-check**: Reviewed after Phase 1 design (research.md, quickstart.md) — no new
violations were introduced; the scope stayed frontend-only; the one new dependency (Font Awesome
Free) was added deliberately and only after the requester explicitly authorized it, superseding the
first planning pass's Material-Icons-only decision (research.md #3); and the decision to keep
sort/pagination as static chrome (research.md #5) was reconfirmed as the proportionate choice rather
than silently expanding scope into new list-management functionality.

## Project Structure

### Documentation (this feature)

```text
appointment-scheduler-specs/008-ui-visual-redesign/
├── plan.md              # This file (/speckit-plan command output)
├── research.md          # Phase 0 output (/speckit-plan command)
├── quickstart.md         # Phase 1 output (/speckit-plan command)
└── tasks.md             # Phase 2 output (/speckit-tasks command - NOT created by /speckit-plan)
```

No `data-model.md` and no `contracts/` are produced for this feature: it introduces no entities
(spec.md Key Entities is explicitly N/A — pure UI restyle) and no new or changed API surface (no
backend involvement at all, per Technical Context above). This matches the precedent set by
feature 002-frontend-material-theme, the other purely presentational feature in this project.

### Source Code (repository root)

```text
modules/appointment-scheduler-web-ui/          # Angular 21 + Angular Material SPA (only module touched)
├── src/
│   ├── styles.scss                       # Existing single theme source — color/typography unchanged;
│   │                                      # gains shared spacing/layout utility rules used by the
│   │                                      # restyled screens (research.md #2)
│   ├── index.html                        # No change — Roboto already linked; Font Awesome is
│   │                                      # consumed via the npm package, not a new CDN <link>
│   ├── app/
│   │   ├── core/
│   │   │   ├── shell/app-shell.component.{html,scss,ts}     # Toolbar re-treated: solid primary
│   │   │   │                                                 # background → white/surface bar with
│   │   │   │                                                 # accent active-link indicator (research.md #4)
│   │   │   ├── login/login.component.html                    # Restyled per mockup (User Story 1)
│   │   │   └── change-password/change-password.component.html  # Restyled via onboarding-form pattern (US4)
│   │   ├── home/
│   │   │   ├── system-admin-home/system-admin-home.component.html   # Restyled per mockup (User Story 2)
│   │   │   ├── clinic-admin-home/…                                   # Restyled via dashboard pattern (US4)
│   │   │   ├── doctor-home/…                                         # Restyled via dashboard pattern (US4)
│   │   │   └── patient-home/…                                        # Restyled via dashboard pattern (US4)
│   │   ├── onboarding/
│   │   │   ├── clinic-onboarding/
│   │   │   │   ├── clinic-onboarding-form.component.html             # Restyled per mockup (US1)
│   │   │   │   └── clinic-settings/clinic-settings.component.html    # Restyled per mockup (US1)
│   │   │   ├── clinic-admin-onboarding/…                             # Restyled via onboarding-form pattern (US4)
│   │   │   ├── doctor-onboarding/
│   │   │   │   ├── doctor-list.component.html                        # Restyled per mockup (US2)
│   │   │   │   └── add-doctor-dialog/…                               # Restyled via onboarding-form pattern (US4)
│   │   │   └── patient-onboarding/
│   │   │       ├── patient-list.component.html                       # Restyled per mockup (US2)
│   │   │       ├── my-clinics.component.html                         # Restyled via list pattern (US4)
│   │   │       └── add-patient-dialog/…                              # Restyled via onboarding-form pattern (US4)
│   │   ├── scheduling/
│   │   │   ├── book-appointment/book-appointment.component.html      # Restyled per mockup (US3)
│   │   │   ├── appointments/appointments-list.component.html         # Restyled via list pattern (US4)
│   │   │   └── doctor-schedule/
│   │   │       ├── doctor-schedule.component.html                    # Restyled via dashboard pattern (US4)
│   │   │       └── add-leave-dialog/…                                # Restyled via onboarding-form pattern (US4)
│   │   └── shared/
│   │       ├── address-form/…                                        # Restyled as part of every form using it
│   │       └── notification/…                                        # No change anticipated (toast styling unaffected)
│   └── ...
└── package.json                          # Gains @fortawesome/angular-fontawesome,
                                           # @fortawesome/fontawesome-svg-core,
                                           # @fortawesome/free-solid-svg-icons,
                                           # @fortawesome/free-regular-svg-icons (research.md #3)

# No changes to modules/appointment-scheduler-backend for this feature.
```

**Structure Decision**: This feature stays entirely inside the existing
`modules/appointment-scheduler-web-ui` project — no new module, directory, or backend involvement.
Every change is either an edit to an existing component's template/stylesheet, or the introduction
of a small set of shared spacing/layout rules in `styles.scss` reused across screens (research.md
#2). No new component library, module, or top-level directory is added, consistent with Constitution
Principle VI and the precedent set by feature 002.

## Complexity Tracking

*No Constitution Check violations — this table intentionally left empty.*
