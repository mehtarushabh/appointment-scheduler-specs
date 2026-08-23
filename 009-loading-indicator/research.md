# Phase 0 Research: Global API Loading Indicator

All items below were decided from the spec, the project constitution, and inspection of the
existing `modules/appointment-scheduler-web-ui` codebase — none require external NEEDS
CLARIFICATION follow-up (the spec's one clarification was already resolved with the requester).

## 1. How to intercept every request without per-screen wiring

- **Decision**: A counter-based `LoadingService` (a `signal<number>` of in-flight requests, exposing
  `isLoading = computed(() => count() > 0)`), incremented/decremented by a new functional
  `loadingInterceptor` registered in `app.config.ts`'s existing
  `provideHttpClient(withInterceptors([...]))` call, right alongside the existing `authInterceptor`.
  The interceptor increments on request start and uses RxJS's `finalize()` operator to decrement —
  guaranteed to run exactly once whether the request succeeds, errors, or is unsubscribed (e.g., the
  user navigates away mid-request).
- **Rationale**: The codebase already has exactly one HTTP interceptor
  (`core/auth.interceptor.ts`), registered the same way, so this is a proven, idiomatic extension
  point already flowing through every service in the app (`ClinicOnboardingService`,
  `AppointmentService`, etc. all use the same injected `HttpClient`) — meeting spec FR-004 ("every
  request... without requiring each individual screen/component to opt in") with zero per-screen
  changes. A counter (not a boolean) is the simplest mechanism that correctly satisfies FR-003
  (no flicker between overlapping requests): the overlay only hides when the count returns to zero,
  regardless of how many requests started or finished in between.
- **Alternatives considered**: A boolean flag toggled per request — rejected because two overlapping
  requests would cause the flag to flip to "not loading" the instant the *first* one finishes, even
  though the second is still in flight, flickering the overlay off prematurely (violates FR-003).
  Per-component loading flags (each screen manages its own `loading` signal before/after its own
  HTTP calls) — rejected as exactly the kind of duplicated, easy-to-forget wiring Constitution
  Principle III and FR-004 exist to avoid; it would also require touching every existing
  service/component in the app instead of one interceptor + one root-level component.

## 2. Where to render the overlay so it truly covers every page

- **Decision**: Render `<app-loading-overlay />` once in `app.html` (the true root component's
  template), alongside `<router-outlet>`, rather than inside `AppShellComponent`.
- **Rationale**: `AppShellComponent` is itself lazy-loaded via the router (`loadComponent` on the
  root `path: ''` route in `app.routes.ts`) and wraps every other route as a child — it is
  effectively the persistent shell already, but it is still one level below the true application
  root. Placing the overlay at the actual root guarantees it is present for the entire lifetime of
  the app, independent of how routing or the shell component's own structure might change in the
  future, and keeps the overlay's rendering decoupled from the shell's own responsibilities (nav/
  toolbar) per Constitution Principle III.
- **Alternatives considered**: Adding the overlay inside `AppShellComponent`'s template next to its
  own `<router-outlet>` — workable today (nothing can call the API before the shell has loaded, so
  there's no real timing gap in practice), but couples an app-wide cross-cutting concern to a
  component whose stated purpose is navigation chrome, and would need to move if the shell's
  structure ever changed; rejected in favor of the strictly-safer, better-separated root placement.

## 3. Spinner animation

- **Decision**: Use Font Awesome's own `animation="spin"` input on the `<fa-icon>` component
  (`@fortawesome/angular-fontawesome`, already added in feature 008-ui-visual-redesign), with the
  `faSpinner` icon from `@fortawesome/free-solid-svg-icons` — matching the user's literal reference
  markup (`<i class="fa-solid fa-spinner">`) via the project's existing Angular-idiomatic Font
  Awesome integration rather than raw `<i>` tags.
- **Rationale**: `FaIconComponent`'s `animation` input already supports `'spin'` as a built-in,
  tested CSS animation shipped by the library — there is nothing to hand-write. This is strictly
  less code and less risk than authoring a custom `@keyframes spin` rule, and keeps every animated
  icon in the app (this one, plus any future ones) using the same mechanism.
- **Alternatives considered**: A hand-written CSS `@keyframes` rotation applied to a plain `<i
  class="fa-solid fa-spinner">` tag (matching the user's literal reference markup byte-for-byte) —
  rejected because the project already standardized on the `<fa-icon>` Angular component API
  instead of raw Font Awesome CSS classes for every other icon in feature 008, and duplicating a
  spin animation the library already provides would be unnecessary code per Constitution Principle
  VI. Angular Material's `mat-progress-spinner` — rejected because the user explicitly asked for the
  Font Awesome spinner glyph specifically, not Material's own spinner.

## 4. Blocking overlay implementation and stacking order

- **Decision**: A `position: fixed`, full-viewport (`inset: 0`) element with a semi-transparent
  scrim background, a centered spinner, and a `z-index` higher than the existing sticky toolbar's
  `z-index: 10` (`app-shell.component.scss`). The overlay element is only present in the DOM at all
  when `LoadingService.isLoading()` is true (an `@if` in the template), so no invisible full-screen
  element sits around intercepting clicks the rest of the time.
- **Rationale**: Directly satisfies spec FR-006 (full-screen blocking overlay) and the toolbar
  stacking-order constraint discovered by inspecting the existing shell CSS; conditionally rendering
  the element (rather than toggling visibility/opacity on an always-present element) is the simplest
  way to guarantee zero interaction-blocking side effects when not loading.
- **Alternatives considered**: Toggling `visibility`/`pointer-events` on an always-rendered overlay
  — rejected as unnecessary extra state to keep in sync (two properties instead of one `@if`) for no
  benefit, since the overlay has no transition/fade requirement in the spec.

## 5. Test strategy for the interceptor

- **Decision**: Test `loadingInterceptor` with Angular's `HttpClientTestingModule` /
  `HttpTestingController` (already the standard way to test interceptors in this ecosystem), driving
  a `LoadingService` instance through `TestBed` and asserting the signal's value before the request
  is flushed, immediately after a successful flush, and again after a flushed error response —
  covering both the success and failure paths spec Edge Cases call out.
- **Rationale**: Constitution Principle V requires new behavior to have tests; `HttpTestingController`
  is the standard, dependency-free (already available via `@angular/common/http/testing`) way to
  drive an interceptor's request/response cycle deterministically in a unit test, without needing a
  real backend.
- **Alternatives considered**: Testing only through an existing service's own spec (e.g., asserting
  `ClinicOnboardingService`'s calls trigger loading) — rejected as indirect and fragile; a dedicated
  interceptor spec isolates the behavior being added and will keep passing regardless of unrelated
  changes to any particular service.
