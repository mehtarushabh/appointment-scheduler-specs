# Implementation Plan: Address Autocomplete

**Branch**: `015-address-autocomplete` | **Date**: 2026-08-23 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `appointment-scheduler-specs/015-address-autocomplete/spec.md`

## Summary

Suggest matching addresses as the user types into Address line 1 (via the Google Maps Places API),
populate every address field when a suggestion is picked, and turn the country field into a
required, first-position, pick-only dropdown listing every country — applied once, in the one
shared `AddressFormComponent` already reused by all six of this app's address-collecting screens.
Per research.md, the Maps API key lives in backend config and is served to the frontend through one
new small, authenticated endpoint, never checked into the frontend's source or build; Places
predictions/details are fetched through Google's classic `AutocompleteService`/`PlacesService` (with
a session token) but rendered through this app's own `MatAutocomplete`, so the suggestion list looks
and behaves like the rest of the app rather than Google's own widget styling.

## Technical Context

**Language/Version**: TypeScript 5.9 in Angular 21 strict mode (frontend); Java 25 + Spring Boot 3
(backend — one new, small endpoint).

**Primary Dependencies**: NEW — `@googlemaps/js-api-loader` (frontend npm package, dynamic Maps JS
script loading). Reuses existing Angular Material (`MatAutocomplete`, `MatSelect`), the existing
shared `AddressFormComponent`/`createAddressFormGroup`, and the existing Spring Boot
constructor-`@Value` config-injection convention (`TokenService`'s precedent).

**Storage**: No schema change, no new migration, no new persisted entity. The Maps API key lives in
backend configuration (`application.yml`), not the database (research.md #2).

**Testing**: Frontend — new unit tests for the new address-autocomplete service (predictions,
session-token/details flow, key fetching, all mocking the Google Maps SDK) and the native
country-list helper; updated `address-form.component.spec.ts` for the country dropdown, the line 1
suggestion wiring, and the line 2 placeholder. Backend — a new `MapsConfigControllerIT` asserting
the new endpoint requires authentication and returns the configured key.

**Target Platform**: Same as prior features — Angular frontend via `ng build` (S3/CloudFront); Spring
Boot backend built and shipped as a Docker image (AWS ECS).

**Project Type**: web — both `modules/appointment-scheduler-web-ui` and
`modules/appointment-scheduler-backend` are touched (the first feature since 011 to touch both
sides).

**Performance Goals**: Matches SC-001 — relevant suggestions within a couple of seconds of the user
pausing while typing. Address line 1 keystrokes are debounced (~300ms) with a 3-character minimum
before requesting predictions (research.md #7), balancing responsiveness against unnecessary billed
Google requests.

**Constraints**: Constitution Principle II (the new endpoint gets an explicit contract before
implementation and a `rest-api.http` sample entry during implementation). Principle III (all
Google Maps/Places integration logic — key fetching, script loading, predictions, place-details
mapping — lives in a new shared frontend service, not inside `AddressFormComponent` itself, which
only renders/dispatches; suggestions render through this app's own `MatAutocomplete`, never
Google's own widget, for visual consistency). Principle VI (the country list is a small
hardcoded array of stable ISO codes, with names from the browser's native `Intl.DisplayNames`,
rather than a new dependency — research.md #4; no new backend validation is added for the country
value — a deliberate, documented proportionality call, research.md #6).

**Scale/Scope**: One new backend endpoint + one new config value + a thin service to read it. One
new frontend service (script loading, key fetching, predictions, place-details mapping) plus a
small native-`Intl`-backed country-list helper. Changes to exactly one existing frontend component
(the shared `AddressFormComponent`) and its template/spec — every one of the six consuming forms
gains the new behavior automatically, none of them are individually touched.

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Principle | Gate | Status |
|---|---|---|
| I. Spec-Driven Development | Spec approved across two `/speckit-specify` rounds plus `/speckit-clarify`, zero open `[NEEDS CLARIFICATION]` markers, before this plan | PASS |
| II. Contract-First Backend (Spring Boot) | One new REST endpoint (`GET /api/v1/config/maps-api-key`) gets an explicit contract (`contracts/maps-config-api.yaml`) before implementation; layered controller → service (mirrors `TokenService`'s `@Value`-injection precedent), no business logic in the controller; a `rest-api.http` entry is added during implementation | PASS |
| III. Component-Driven Frontend (Angular) | New Google Maps/Places logic lives entirely in a new shared service (script loading, key fetch, predictions, details-mapping); `AddressFormComponent` only renders/dispatches, matching the existing split; the one shared component change reaches all six consuming forms without touching any of them individually | PASS |
| IV. Data Integrity & Schema Governance (PostgreSQL) | N/A — no schema change; nothing new is stored; the Address value object's shape is unchanged (data-model.md) | PASS |
| V. Test-First & Automated Quality Gates | New Vitest coverage for the new frontend service and country-list helper, updated `AddressFormComponent` spec; new backend `MapsConfigControllerIT` | PASS |
| VI. Simplicity, Naming Clarity & Proportionate Security | Country codes are a small, stable, hardcoded array (names still come from `Intl.DisplayNames`, not also hardcoded) rather than a new dependency (research.md #4); no new backend validation complexity added for country, a deliberate, documented call against this project's assessed low-threat risk profile (research.md #6); no service-layer invented beyond the one thin service needed to mirror this codebase's existing config-injection convention | PASS |

No violations identified. Complexity Tracking table below is empty.

**Post-Phase 1 re-check**: Reviewed after Phase 1 design (data-model.md, contracts/, quickstart.md)
— no new violations. The one new endpoint stays a single, minimal `GET`; no additional endpoints or
schema surface were introduced during design.

## Project Structure

### Documentation (this feature)

```text
appointment-scheduler-specs/015-address-autocomplete/
├── plan.md              # This file (/speckit-plan command output)
├── research.md          # Phase 0 output (/speckit-plan command)
├── data-model.md        # Phase 1 output (/speckit-plan command)
├── quickstart.md        # Phase 1 output (/speckit-plan command)
├── contracts/           # Phase 1 output (/speckit-plan command)
└── tasks.md             # Phase 2 output (/speckit-tasks command - NOT created by /speckit-plan)
```

### Source Code (repository root)

```text
modules/appointment-scheduler-backend/             # Java 25 + Spring Boot 3
├── src/main/java/com/appointmentscheduler/
│   ├── controller/
│   │   └── MapsConfigController.java              # NEW — GET /api/v1/config/maps-api-key
│   ├── service/
│   │   └── MapsConfigService.java                 # NEW — @Value-injected key, mirrors TokenService's precedent
│   └── dto/
│       └── MapsConfigDtos.java                    # NEW — MapsApiKeyResponse(String apiKey)
├── src/main/resources/
│   └── application.yml                            # CHANGED — new appointment-scheduler.integrations.google-maps.api-key
├── src/test/java/com/appointmentscheduler/integration/
│   └── MapsConfigControllerIT.java                # NEW
└── rest-api.http                                   # CHANGED — new sample entry (implementation step)

modules/appointment-scheduler-web-ui/               # Angular 21 + Angular Material
├── package.json                                     # CHANGED — adds @googlemaps/js-api-loader
└── src/app/
    └── shared/
        ├── address-form/
        │   ├── address-form.component.ts            # CHANGED — country as first field (mat-select), line 1 autocomplete wiring
        │   ├── address-form.component.html           # CHANGED
        │   └── address-form.component.spec.ts        # CHANGED
        ├── google-maps/
        │   ├── address-autocomplete.service.ts       # NEW — key fetch + script load + predictions + place-details mapping
        │   └── address-autocomplete.service.spec.ts  # NEW
        └── country-list.ts                           # NEW — Intl-derived list of every country
            country-list.spec.ts                      # NEW
```

`modules/appointment-scheduler-backend/` gains one small endpoint; every other backend area is
untouched. On the frontend, only the one shared `address-form/` component and two new small,
single-purpose `shared/` helpers change — none of the six forms that consume `AddressFormComponent`
need any edit of their own.

**Structure Decision**: Small, contained cross-stack change — one new backend endpoint for key
delivery, one new frontend service for the Places integration, one new frontend helper for the
country list, and edits confined to the single existing shared address component that every
consuming screen already reuses (research.md #2, #3, #4).

## Complexity Tracking

*No Constitution Check violations — this table intentionally left empty.*
