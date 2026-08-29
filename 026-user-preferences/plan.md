# Implementation Plan: User Preferences

**Branch**: `026-user-preferences` | **Date**: 2026-08-27 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `appointment-scheduler-specs/026-user-preferences/spec.md`

## Summary

Every user gets a new "Preferences" panel in Edit Profile holding one setting today — Default
Landing Page — stored as a JSONB column on `users` (confirming the user's own suggested approach,
research.md #1) so future preferences are just new keys, never a new migration. The value stored
and returned is the literal route path itself (e.g. `/appointments`), not an abstract key, so
neither the backend nor the frontend needs a separate key-to-route translation table
(research.md #2). The one genuinely new piece of frontend wiring is the login flow: after a
successful login, the app now fetches this same preference once and navigates there instead of
always `/home` (research.md #3) — everything else (the dropdown, its options, saving) follows the
exact self-contained-panel pattern every other Edit Profile section already uses.

## Technical Context

**Language/Version**: Java 25 + Spring Boot 3 (backend); TypeScript 5.9 in Angular 21 strict mode
(frontend).

**Primary Dependencies**: No new dependency on either side — Jackson (already present via
`spring-boot-starter-web`) handles the JSON (de)serialization; no new Hibernate-specific JSON
type mapping is introduced (research.md #1).

**Storage**: PostgreSQL. One new, purely additive migration (`V20`) adding a nullable-free
`users.preferences JSONB NOT NULL DEFAULT '{}'` column. Not destructive, so Constitution
Principle IV's two-step (backfill-then-drop) treatment doesn't apply.

**Testing**: Backend — new `UserPreferencesControllerIT` covering: a fresh account's
`GET /me/preferences` returns `/home`; saving a role-appropriate path and reading it back;
rejecting a path that isn't available to the caller's role; a stale/no-longer-valid saved value
reading back as `/home` instead of the stale value (FR-007); confirming Doctor onboarding etc.
remain unaffected (no new required field there). Frontend — new
`user-preferences.service.ts`/`preferences-section.component.ts` specs following the existing
section-component test pattern; `login.component.spec.ts` extended to cover redirecting to a
fetched non-Home preference and falling back to `/home` when none is set or the fetch fails.

**Target Platform**: Same as every other feature — Spring Boot backend as a Docker image on AWS
ECS; Angular frontend via `ng build`, served from S3/CloudFront.

**Project Type**: web (both `modules/appointment-scheduler-backend` and
`modules/appointment-scheduler-web-ui` are touched).

**Performance Goals**: SC-001/SC-002 — the added login-time fetch is one small JSON object, no
different in cost from the `GET /me` call login already makes today.

**Constraints**: Constitution Principle II (contract-first —
`contracts/user-preferences-api.yaml` before code; layered architecture preserved; `rest-api.http`
gains an entry; a *separate* `/me/preferences` endpoint rather than folding a growing preferences
blob into the already-deliberately-lean `MyProfileResponse` — exactly the "growing profile data
on a separate endpoint" case this principle already calls out by name). Principle III
(`PreferencesSectionComponent` is one more self-contained, independently-saved panel, reusing the
established pattern; the per-role page list is extracted into one small shared constant so
`AppShellComponent`'s nav and this dropdown's options can't drift apart — two real, simultaneous
consumers, not speculative reuse, research.md #4). Principle IV (single additive migration).
Principle V (test coverage as described in Testing above). Principle VI (the stored value is the
route path itself, avoiding a second translation table nobody needs yet; the shared nav-links
extraction is justified by two concrete consumers existing today, not "might need it later").

**Scale/Scope**: Backend — 1 new migration; `User` gains 1 field (`preferences`, raw JSON
string); 1 new DTO file (`UserPreferencesDtos`); 1 new controller
(`UserPreferencesController`), 1 new service (`UserPreferencesService`, owning the
role-to-allowed-paths validation and the stale-value-falls-back-to-Home read logic). Frontend —
`models.ts` updated; 1 new shared constant (`shared/nav-links.ts`, extracted from
`AppShellComponent`); 1 new service (`shared/preferences/user-preferences.service.ts`, following
`ProfileService`'s cache-once-per-page-load pattern); 1 new section component
(`preferences-section`, used from both Edit Profile branches); `LoginComponent` changed to fetch
the preference and navigate accordingly instead of a hardcoded `/home`.

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Principle | Gate | Status |
|---|---|---|
| I. Spec-Driven Development | Spec approved, zero open `[NEEDS CLARIFICATION]` markers; the user's own JSON-storage suggestion is confirmed and cited as the source of that decision in research.md rather than presented as independently derived | PASS |
| II. Contract-First Backend (Spring Boot) | `contracts/user-preferences-api.yaml` written before code; layered architecture preserved; `rest-api.http` entry added; preferences live on their own endpoint rather than inflating `MyProfileResponse` — the exact scenario Principle II's own text anticipates | PASS |
| III. Component-Driven Frontend (Angular) | `PreferencesSectionComponent` reuses the existing self-contained-panel pattern; the per-role page list is shared between `AppShellComponent` and this component via one small extracted constant rather than duplicated or left to drift | PASS |
| IV. Data Integrity & Schema Governance (PostgreSQL) | Single additive migration (`V20`, one nullable-free JSONB column with a database-level default) — no destructive change, so the two-step treatment correctly doesn't apply | PASS |
| V. Test-First & Automated Quality Gates | New coverage for save/read-back, role-scoped validation, the stale-value fallback (FR-007), and the login-redirect behavior (including the "fetch fails or nothing is set" fallback to Home) | PASS |
| VI. Simplicity, Naming Clarity & Proportionate Security | Stores the literal route path (no redundant key-to-path table); the shared nav-links constant is justified by two simultaneous real consumers, not spec built ahead of need; no generic "preferences framework" — one JSONB column and one typed DTO, extended by adding fields later, per FR-009 | PASS |

No violations identified. Complexity Tracking table below is empty.

**Post-Phase 1 re-check**: Reviewed after Phase 1 design (data-model.md, contracts/,
quickstart.md) — no new violations. Confirmed `LoginComponent`'s existing `/home`-dispatch
architecture (a single generic route that role-dispatches internally, per its own existing code
comment) means the login-redirect change is a one-line replacement of a hardcoded path with a
fetched one, not a restructuring of routing — the risk this re-check was watching for (a larger,
riskier routing change than the spec actually calls for) does not occur.

## Project Structure

### Documentation (this feature)

```text
appointment-scheduler-specs/026-user-preferences/
├── plan.md              # This file (/speckit-plan command output)
├── research.md          # Phase 0 output (/speckit-plan command)
├── data-model.md        # Phase 1 output (/speckit-plan command)
├── quickstart.md         # Phase 1 output (/speckit-plan command)
├── contracts/
│   └── user-preferences-api.yaml   # Phase 1 output — new endpoint
└── tasks.md              # Phase 2 output (/speckit-tasks command - NOT created by /speckit-plan)
```

### Source Code (repository root)

```text
modules/appointment-scheduler-backend/          # Java 25 + Spring Boot 3
├── src/main/resources/db/migration/
│   └── V20__add_preferences_to_users.sql     # NEW — 1 additive JSONB column, DB-level default '{}'
├── src/main/java/com/appointmentscheduler/
│   ├── model/
│   │   └── User.java                         # CHANGED — preferences field (raw JSON String) + getter/setter
│   ├── dto/
│   │   └── UserPreferencesDtos.java          # NEW — UserPreferencesResponse, UpdateUserPreferencesRequest
│   ├── controller/
│   │   └── UserPreferencesController.java    # NEW — GET/PATCH /api/v1/me/preferences
│   └── service/
│       └── UserPreferencesService.java       # NEW — role-to-allowed-paths validation; stale-value → Home fallback on read; JSON (de)serialization
├── src/test/java/com/appointmentscheduler/integration/
│   └── UserPreferencesControllerIT.java      # NEW
└── rest-api.http                             # CHANGED — new endpoint entry

modules/appointment-scheduler-web-ui/           # Angular 21 + Angular Material
├── src/app/shared/
│   ├── models.ts                             # CHANGED — UserPreferencesResponse, UpdateUserPreferencesRequest
│   ├── nav-links.ts                           # NEW — ROLE_NAV_LINKS + NavLink, extracted from app-shell.component.ts (research.md #4)
│   └── preferences/
│       ├── user-preferences.service.ts        # NEW — getPreferences()/updatePreferences(), page-load cache
│       └── preferences-section/               # NEW
│           └── preferences-section.component.ts(+.html+.spec.ts)
├── src/app/core/
│   ├── shell/app-shell.component.ts           # CHANGED — imports ROLE_NAV_LINKS from shared/nav-links.ts instead of its own private copy
│   ├── login/login.component.ts(+.spec.ts)    # CHANGED — fetches the preference on successful login, navigates there instead of a hardcoded '/home'
│   └── edit-profile/edit-profile.component.html  # CHANGED — <app-preferences-section> added to both role branches
```

**Structure Decision**: A full-stack feature comparable in size to 022/024 — one new backend
endpoint/service/migration, plus a small, well-contained frontend surface (one new shared panel,
one small shared-constant extraction with two real consumers, and a small, targeted change to the
login flow). No new route is added; the existing `/home` dispatch route is reused as one of the
valid preference values.

## Complexity Tracking

*No Constitution Check violations — this table intentionally left empty.*
