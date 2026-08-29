# Phase 0 Research: User Preferences

## 1. Storage: a JSONB column, mapped as a raw JSON string

**Decision**: `users.preferences JSONB NOT NULL DEFAULT '{}'`, mapped on the `User` entity as a
plain `String` field (the raw JSON text) via Hibernate 6's `@JdbcTypeCode(SqlTypes.JSON)` —
`@Column(columnDefinition = "jsonb") @JdbcTypeCode(SqlTypes.JSON) private String preferences;`.
`UserPreferencesService` (de)serializes that string to/from the typed
`UserPreferencesResponse`/`UpdateUserPreferencesRequest` DTOs via Jackson's `ObjectMapper`
(already present via `spring-boot-starter-web`) — the entity itself never holds a typed
preferences object, only the raw JSON text.

**Rationale**: This is the user's own suggested approach, confirmed sound here rather than
independently re-derived — the standard pattern for an arbitrary, growing set of per-user
settings (FR-009), avoiding a schema migration for every future preference. Mapping it as a raw
`String` (not a full Java-object-graph JSON mapping) keeps the entity itself simple and avoids any
new, unproven-in-this-codebase Hibernate JSON-object-mapping behavior interacting with
`ddl-auto: validate` — the column is still genuinely `jsonb` at the database level (so Postgres
itself rejects malformed JSON), but from Hibernate's perspective it's exactly as simple as any
other string column.

**Alternatives considered**: One column per preference — rejected outright; this is precisely
what FR-009 rules out (a new migration for every future preference). A separate
key-value `user_preferences` table (entity-attribute-value pattern) — rejected: EAV tables lose
type safety entirely (every value becomes text), are awkward to map with JPA, and offer no real
advantage here over a JSON blob for what is, and is expected to remain, a small, per-user
settings document. Hibernate's full object-graph JSON mapping (a real `UserPreferences` Java class
field instead of a raw string) — rejected for now as unnecessary complexity for the first feature
to touch this pattern in this codebase; revisit only if raw-string (de)serialization in the
service layer ever becomes genuinely burdensome.

## 2. The stored value is the literal route path, not an abstract key

**Decision**: `defaultLandingPage` stores and returns the actual route path a user would already
navigate to (e.g. `/appointments`, `/clinic-settings`, `/home`) — not an internal enum/key that
the frontend would need to translate into a path.

**Rationale**: The frontend already has exactly this list, as route paths, in
`AppShellComponent`'s `ROLE_NAV_LINKS` (research.md #4) — storing anything other than the path
itself would mean maintaining a second, redundant key-to-path table for no benefit. The backend
still validates every submitted value against that same role-scoped set (research.md #5) — storing
the path doesn't weaken validation, it just avoids inventing a parallel vocabulary for the same
thing.

**Alternatives considered**: An abstract key (e.g. `"APPOINTMENTS"`) resolved to a path on the
frontend — rejected: adds a translation step and a second place that must stay in sync with the
actual route table, for a feature that already has direct access to the real paths on both ends.

## 3. Login flow: a lightweight preferences fetch, orchestrated by `LoginComponent` itself

**Finding**: `LoginComponent.submit()` today always calls `this.router.navigateByUrl('/home')` on
a successful `AuthService.login()` — a single generic route that role-dispatches internally (its
own existing code comment: "the `home` route dispatches to the right one for the logged-in role
via roleGuard, so login itself no longer needs to know where each role belongs"). `AuthService`
itself is deliberately minimal — its own prior research.md (feature 003) already establishes that
`MeResponse` was "deliberately kept off `LoginResponse`" to keep the auth session lean; the same
reasoning applies to preferences.

**Decision**: `LoginComponent.submit()`'s success callback calls the new
`UserPreferencesService.getPreferences()` immediately after a successful `auth.login()`, then
navigates to the returned `defaultLandingPage` instead of a hardcoded `/home` (which is itself
just the default value FR-004 already requires, so "no preference set" and "explicitly set to
Home" both resolve to the same `/home` navigation with no special-casing needed). If the
preferences fetch itself errors for any reason, `LoginComponent` falls back to `/home` rather than
blocking or failing the login that already succeeded (FR-006's spirit — this preference should
never be capable of preventing a successful login from completing).

**Rationale**: Keeps `AuthService`'s scope exactly as narrow as it already is (session/token
concerns only), matching how `ProfileService`/`PatientProfileService`/`DoctorProfileService` are
already separate, focused services rather than folded into `AuthService`. `LoginComponent` already
owns the "where do I navigate after login" decision today — extending that same decision to
consult one more small, fast fetch is a natural, minimal change to the one place that already
makes this call, not a new responsibility for a new component.

**Alternatives considered**: Fetching preferences as part of `AuthService.login()`'s own chain
(alongside its existing `POST /auth/login` → `GET /me` sequence) — rejected: would broaden
`AuthService`'s established, deliberately-minimal scope to include profile-adjacent data it has
never held, for a decision (`where to navigate`) that isn't really an auth/session concern in the
first place.

## 4. A shared `ROLE_NAV_LINKS` constant, not two copies

**Finding**: `AppShellComponent` already has a private `ROLE_NAV_LINKS: Record<UserRole, NavLink[]>`
driving the top nav. `PreferencesSectionComponent`'s dropdown needs exactly the same
per-role list of available pages (spec.md FR-003/Assumptions: "available pages" = the pages a
role already sees in navigation) — a second, independently-maintained copy would drift the moment
either one is edited without remembering the other.

**Decision**: Extract `ROLE_NAV_LINKS`/`NavLink` into `shared/nav-links.ts`; `AppShellComponent`
imports it instead of declaring its own copy, and `PreferencesSectionComponent` imports the same
constant for its dropdown options (plus "Home page" itself, which `AppShellComponent` doesn't need
to list separately since its own "Home" is just the title/logo link, not a `ROLE_NAV_LINKS` entry).

**Rationale**: Two real, simultaneous consumers of the identical data justify this extraction
under Constitution Principle VI's own bar ("extract only once occurrences are truly identical and
duplication has become genuinely costly to maintain") — this isn't speculative reuse for a future
that might not arrive, both consumers exist in this same feature.

## 5. Role-scoped validation and the stale-value-falls-back-to-Home read behavior

**Decision**: `UserPreferencesService` holds a backend-side `Map<Role, Set<String>>` of valid
paths (mirroring `shared/nav-links.ts`'s per-role lists, plus `/home` always valid for every
role) — the same duplication-of-values tradeoff `research.md #2` already accepts, since the
backend must independently validate rather than trust the client (Constitution Principle VI:
"input validation at system boundaries" is a required fundamental, not optional). On
`updatePreferences()`, a submitted path outside the caller's own role's set is rejected
(`BadRequestException`, matching every other role-scoped validation already in this codebase). On
`getPreferences()`, if the *stored* value is no longer in the caller's current valid set (a role
change, or a page removed in a later release — spec.md Edge Cases), the response substitutes
`/home` rather than returning the stale value — this one read-path check covers both the Edit
Profile dropdown and the login-time lookup automatically, since both call the same endpoint
(FR-007).

**Alternatives considered**: Validating only on write, trusting whatever's already stored on
read — rejected: doesn't satisfy FR-007, since a value valid when saved could become invalid
later (a role change, or a page being removed) with nothing left to catch it.
