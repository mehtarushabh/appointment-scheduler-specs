# Implementation Plan: Global API Loading Indicator

**Branch**: `009-loading-indicator` | **Date**: 2026-08-22 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `appointment-scheduler-specs/009-loading-indicator/spec.md`

## Summary

Show a single, app-wide, full-screen blocking overlay with an animated Font Awesome spinner
whenever at least one HTTP request to the backend is in flight, on every page. Technical approach:
a small counter-based `LoadingService` (a signal tracking how many requests are currently
in-flight) driven by a new functional `loadingInterceptor` registered alongside the existing
`authInterceptor` in `app.config.ts`'s `provideHttpClient(withInterceptors([...]))` call — so every
request through the app's shared `HttpClient` is covered automatically, with zero per-component
wiring. A new `LoadingOverlayComponent`, rendered once at the true application root (`app.html`,
outside/above the persistent `AppShellComponent` shell), reads that service's signal and shows/hides
a fixed, full-viewport overlay containing `<fa-icon [icon]="faSpinner" animation="spin">` — reusing
Font Awesome (already added in feature 008-ui-visual-redesign) rather than introducing a new
dependency or hand-written CSS `@keyframes`. No backend, database, or API contract changes are
involved; this is a frontend-only interaction-layer addition.

## Technical Context

**Language/Version**: TypeScript 5.9 in Angular 21 strict mode (frontend only) — no backend
involvement in this feature

**Primary Dependencies**: Angular's `HttpClient` interceptor API (`HttpInterceptorFn`, already used
by the existing `authInterceptor`) and RxJS's `finalize()` operator (already a transitive
dependency via Angular/RxJS) for guaranteed start/end bookkeeping; Font Awesome
(`@fortawesome/angular-fontawesome`, `@fortawesome/free-solid-svg-icons`), already added in feature
008, supplies both the spinner glyph and its built-in `animation="spin"` CSS animation — no new
npm dependency is introduced.

**Storage**: N/A — no data/schema changes

**Testing**: The Angular CLI's existing component/service test runner (vitest, per `package.json`).
New behavior gets new tests, per Constitution Principle V: `loading.service.spec.ts` (counter
increments/decrements correctly, `isLoading()` reflects 0-vs-nonzero), `loading.interceptor.spec.ts`
(using `HttpClientTestingModule`/`HttpTestingController`, verifying the service's counter goes up
on request start and back down on both successful and failed responses), and
`loading-overlay.component.spec.ts` (renders only when the service reports loading).

**Target Platform**: Same as prior features — static assets built via `ng build`, served from
S3/CloudFront; no server process

**Project Type**: web (frontend-only slice of the existing web application; matches Option 2 in
Project Structure below, scoped entirely to `modules/appointment-scheduler-web-ui`)

**Performance Goals**: The overlay must appear/disappear within ~100ms of request start/end (spec
SC-002) — trivially satisfied by a synchronous signal update with no debounce/delay in front of it.

**Constraints**: Constitution Principle III (component-driven frontend — one shared service/
interceptor/component, no per-screen loading-flag duplication); Principle VI (proportionate
simplicity — reuse the existing interceptor pattern and the already-added Font Awesome dependency
rather than introducing a new one); the overlay must sit above the existing sticky toolbar
(`app-shell.component.scss`'s `.app-shell-toolbar` uses `z-index: 10`), so it needs a higher
`z-index`; per spec FR-006, the overlay is an intentionally blocking, full-viewport layer, not a
non-blocking indicator; per spec edge cases, the overlay must never get stuck visible — `finalize()`
guarantees the interceptor's `end()` call fires exactly once per request regardless of success,
error, or unsubscription (e.g., navigating away mid-request).

**Scale/Scope**: Every existing screen in `modules/appointment-scheduler-web-ui` that makes an HTTP
request through the shared `HttpClient` — i.e., effectively every screen in the application (all
already go through the existing `authInterceptor`, so the same coverage applies here with zero
additional wiring per screen).

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Principle | Gate | Status |
|---|---|---|
| I. Spec-Driven Development | Spec approved (its one `[NEEDS CLARIFICATION]` marker resolved with the requester) before this plan; plan precedes implementation | PASS |
| II. Contract-First Backend (Spring Boot) | N/A — this feature makes no backend or API changes | N/A |
| III. Component-Driven Frontend (Angular) | One shared `LoadingService`, one shared `loadingInterceptor`, one shared `LoadingOverlayComponent` — registered once at the app's HTTP-client/root level, not duplicated per screen or component; the interceptor follows the exact same functional-interceptor pattern already established by `authInterceptor` | PASS |
| IV. Data Integrity & Schema Governance (PostgreSQL) | N/A — no schema or data changes | N/A |
| V. Test-First & Automated Quality Gates | New tests written for all three new units (`LoadingService`, `loadingInterceptor`, `LoadingOverlayComponent`) covering the counter logic, both success and error paths, and render-visibility — before/alongside implementation | PASS |
| VI. Simplicity, Naming Clarity & Proportionate Security | Reuses the existing interceptor pattern and the already-added Font Awesome dependency (its built-in `animation="spin"`, not hand-rolled CSS keyframes); a plain counter signal is the simplest mechanism that correctly handles overlapping requests (FR-003) without extra debounce/timer complexity beyond what the spec calls for | PASS |

No violations identified. Complexity Tracking table below is empty.

**Post-Phase 1 re-check**: Reviewed after Phase 1 design (research.md, quickstart.md) — no new
violations were introduced; the scope stayed frontend-only, no new npm dependency was added, and the
counter-based approach (research.md #1) was reconfirmed as sufficient for FR-003's overlapping-
request requirement without needing a more complex per-request tracking structure.

## Project Structure

### Documentation (this feature)

```text
appointment-scheduler-specs/009-loading-indicator/
├── plan.md              # This file (/speckit-plan command output)
├── research.md          # Phase 0 output (/speckit-plan command)
├── quickstart.md         # Phase 1 output (/speckit-plan command)
└── tasks.md             # Phase 2 output (/speckit-tasks command - NOT created by /speckit-plan)
```

No `data-model.md` and no `contracts/` are produced for this feature: it introduces no entities
(spec.md Key Entities is explicitly N/A) and no new or changed backend API surface — the interceptor
observes existing outgoing requests/responses, it doesn't define a new contract. This matches the
precedent set by features 002-frontend-material-theme and 008-ui-visual-redesign, the other purely
frontend-interaction features in this project.

### Source Code (repository root)

```text
modules/appointment-scheduler-web-ui/          # Angular 21 + Angular Material SPA (only module touched)
├── src/
│   ├── app/
│   │   ├── app.ts                        # No change — still just <router-outlet>'s host component
│   │   ├── app.html                      # Gains <app-loading-overlay /> alongside <router-outlet>,
│   │   │                                 # so the overlay sits outside/above the AppShellComponent
│   │   │                                 # shell and is guaranteed present on every route (research.md #2)
│   │   ├── app.config.ts                 # `withInterceptors([authInterceptor, loadingInterceptor])`
│   │   │                                 # — one line added to the existing interceptor array
│   │   └── shared/
│   │       └── loading/                  # NEW — mirrors the existing shared/notification/ shape
│   │           ├── loading.service.ts            # Counter-based isLoading signal
│   │           ├── loading.service.spec.ts
│   │           ├── loading.interceptor.ts        # Functional interceptor, same pattern as auth.interceptor.ts
│   │           ├── loading.interceptor.spec.ts
│   │           ├── loading-overlay.component.ts
│   │           ├── loading-overlay.component.html
│   │           ├── loading-overlay.component.scss
│   │           └── loading-overlay.component.spec.ts
│   └── ...
└── package.json                          # No change — no new dependency

# No changes to modules/appointment-scheduler-backend for this feature.
```

**Structure Decision**: This feature stays entirely inside the existing
`modules/appointment-scheduler-web-ui` project — no new module, directory, or backend involvement.
The new `shared/loading/` folder mirrors the existing `shared/notification/` folder's shape (a
single-purpose, app-wide UI feedback mechanism), keeping the same organizational pattern rather than
inventing a new one, consistent with Constitution Principle VI.

## Complexity Tracking

*No Constitution Check violations — this table intentionally left empty.*
