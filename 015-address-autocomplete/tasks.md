---

description: "Task list for Address Autocomplete"
---

# Tasks: Address Autocomplete

**Input**: Design documents from `appointment-scheduler-specs/015-address-autocomplete/`

**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/, quickstart.md

**Tests**: Included — plan.md's Testing section explicitly calls for a new backend integration
test and new frontend unit tests (Constitution Principle V).

**Organization**: This feature has a single user story (P1). Tasks are grouped Setup → User
Story 1 → Polish. This is the first feature since 011 to touch both the backend and the frontend.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Maps the task to the user story it belongs to (US1)
- Include exact file paths in descriptions

## Path Conventions

Two projects: `modules/appointment-scheduler-backend/` (Java 25 + Spring Boot 3) and
`modules/appointment-scheduler-web-ui/` (Angular 21 + Angular Material).

---

## Phase 1: Setup

**Purpose**: Add the one new dependency and the one new configuration value this feature needs.

- [X] T001 [P] Add `@googlemaps/js-api-loader` (runtime) and `@types/google.maps` (dev) to
      `modules/appointment-scheduler-web-ui/package.json` and install them
- [X] T002 [P] Add the `appointment-scheduler.integrations.google-maps.api-key` placeholder to
      `modules/appointment-scheduler-backend/src/main/resources/application.yml`, mirroring the
      existing `appointment-scheduler.security.*` placeholder-value convention

**Note**: No separate Foundational phase — this feature has only one user story, and Setup already
covers everything shared before implementation begins.

---

## Phase 2: User Story 1 - Getting an address right the first time (Priority: P1) 🎯 MVP

**Goal**: Suggest matching addresses as the user types into Address line 1 (Google Places, via a
backend-supplied API key), populate every field when a suggestion is picked, and make country a
required, first-position, pick-only dropdown listing every country — all inside the one shared
`AddressFormComponent` every address-collecting screen already reuses.

**Independent Test**: Run quickstart.md Scenarios 1-7 — open any one address form, confirm
suggestions appear below Address line 1 as you type, picking one fills in every field, edits
afterward are kept, manual entry always still works, country is first/required/pick-only listing
every country, Address line 2's placeholder shows it's optional, and the same behavior holds on at
least two other address forms without any change of their own.

### Tests for User Story 1

> **NOTE: Write these tests FIRST, ensure they FAIL before implementation (Constitution Principle V)**

- [X] T003 [P] [US1] Write `MapsConfigControllerIT` in
      `modules/appointment-scheduler-backend/src/test/java/com/appointmentscheduler/integration/MapsConfigControllerIT.java`
      — asserts `GET /api/v1/config/maps-api-key` returns `403` with no/invalid bearer token, and
      `200` with the configured key for an authenticated caller of any role (fails until T006-T008)
- [X] T004 [P] [US1] Write `country-list.spec.ts` in
      `modules/appointment-scheduler-web-ui/src/app/shared/country-list.spec.ts` — asserts the
      exported list covers every ISO region (via `Intl.supportedValuesOf('region')`), each entry
      has a code and a human-readable display name, with no duplicates (fails until T010)
- [X] T005 [P] [US1] Write `address-autocomplete.service.spec.ts` in
      `modules/appointment-scheduler-web-ui/src/app/shared/google-maps/address-autocomplete.service.spec.ts`
      — mocking `@googlemaps/js-api-loader` and the `google.maps.places` SDK, asserts: the API key
      is fetched once and cached, not re-fetched per call; predictions are debounced and skipped
      below the minimum input length (research.md #7); picking a prediction fetches place details
      and maps `address_components` to `AddressFormValue` per research.md #5, leaving address line
      2 unset (fails until T011)

### Implementation for User Story 1

- [X] T006 [P] [US1] Create `MapsConfigDtos.java` in
      `modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/dto/MapsConfigDtos.java`
      with `public record MapsApiKeyResponse(String apiKey) {}`
- [X] T007 [P] [US1] Create `MapsConfigService.java` in
      `modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/service/MapsConfigService.java`,
      constructor-injecting `@Value("${appointment-scheduler.integrations.google-maps.api-key}")`
      and exposing a plain `String getApiKey()`, mirroring `TokenService`'s existing `@Value`
      precedent
- [X] T008 [US1] Create `MapsConfigController.java` in
      `modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/controller/MapsConfigController.java`
      exposing `GET /api/v1/config/maps-api-key`, returning `MapsApiKeyResponse` from
      `MapsConfigService` per `contracts/maps-config-api.yaml` (depends on T006, T007; makes T003
      pass)
- [X] T009 [US1] Add a sample request entry for `GET /api/v1/config/maps-api-key` to
      `modules/appointment-scheduler-backend/rest-api.http` (Constitution Principle II; depends on
      T008)
- [X] T010 [P] [US1] Create `country-list.ts` in
      `modules/appointment-scheduler-web-ui/src/app/shared/country-list.ts`, exporting the full
      country list derived from `Intl.supportedValuesOf('region')` + `Intl.DisplayNames`
      (research.md #4; makes T004 pass)
- [X] T011 [US1] Create `address-autocomplete.service.ts` in
      `modules/appointment-scheduler-web-ui/src/app/shared/google-maps/address-autocomplete.service.ts`
      — fetches/caches the API key from `GET /api/v1/config/maps-api-key`, loads the Maps JS script
      via `@googlemaps/js-api-loader`, and exposes a debounced predictions method
      (`AutocompleteService` + one `AutocompleteSessionToken` per interaction) and a
      details-then-map method (`PlacesService.getDetails()` → `AddressFormValue`) per research.md
      #1-#3, #5, #7 (depends on T009; makes T005 pass)
- [X] T012 [US1] Update `address-form.component.ts` in
      `modules/appointment-scheduler-web-ui/src/app/shared/address-form/address-form.component.ts`
      to inject `AddressAutocompleteService` and the country list, exposing what the template
      needs: a predictions signal/observable for Address line 1, a `selectSuggestion()` handler
      that patches the whole form group, and the country options list (depends on T010, T011)
- [X] T013 [US1] Update `address-form.component.html` in
      `modules/appointment-scheduler-web-ui/src/app/shared/address-form/address-form.component.html`:
      move Country to the first field as a required `<mat-select>` (no free-text input) listing
      every country, wire Address line 1 to a `matAutocomplete` panel bound to the component's
      predictions, and add "(Optional)" placeholder text to Address line 2 (depends on T012)
- [X] T014 [US1] Update `address-form.component.spec.ts` in
      `modules/appointment-scheduler-web-ui/src/app/shared/address-form/address-form.component.spec.ts`
      with cases asserting: Country renders first and as a select-only, required field; typing in
      Address line 1 requests and renders predictions; picking one populates every field; Address
      line 2's placeholder text marks it optional (depends on T013)

**Checkpoint**: User Story 1 is fully functional and independently testable — T003-T005 now pass,
and quickstart.md Scenarios 1-7 can be run live.

---

## Phase 3: Polish & Cross-Cutting Concerns

**Purpose**: Confirm automated gates on both projects and run final live validation.

- [X] T015 [P] Run `./gradlew.bat test` in `modules/appointment-scheduler-backend` — confirm
      `MapsConfigControllerIT` and the full existing suite pass (first backend test run needed
      since feature 011)
- [X] T016 [P] Run `npm test` in `modules/appointment-scheduler-web-ui` — confirm T004/T005/T014's
      new cases and the full existing suite pass
- [X] T017 [P] Run `npm run stylelint` in `modules/appointment-scheduler-web-ui` — confirm no
      violations in any new country-dropdown/suggestion-list styling
- [X] T018 Execute quickstart.md Scenarios 1-7 live end-to-end (at least two different address
      forms, per Scenario 7) per
      `appointment-scheduler-specs/015-address-autocomplete/quickstart.md`
- [X] T019 Stop any local dev servers started for live verification (backend `bootRun`, frontend
      `npm start`), per the project's Development Workflow & Quality Gates — unless verification
      instead reused servers the developer already had running, in which case leave those running

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies — can start immediately
- **User Story 1 (Phase 2)**: Depends on Setup (T001, T002)
- **Polish (Phase 3)**: Depends on User Story 1 (Phase 2) being complete

### Within User Story 1

- T003, T004, T005 (tests) MUST be written and failing before their corresponding implementation
  tasks
- T006 and T007 are independent of each other; T008 depends on both (it wraps the service's value
  in the DTO) and makes T003 pass
- T009 depends on T008 (documents the finished endpoint)
- T010 is independent of the backend tasks; T004 depends only on it
- T011 depends on T009 (calls the real endpoint path) and makes T005 pass
- T012 depends on T010 and T011; T013 depends on T012; T014 depends on T013

### Parallel Opportunities

- T001 and T002 can run in parallel (different projects, no shared file)
- T003, T004, T005 can run in parallel (different files, each mocking what it needs rather than
  depending on the others)
- T006 and T007 can run in parallel (different files, no dependency on each other)
- T010 can run in parallel with any of T003, T004, T005, T006, T007, T008, T009 (independent file)
- T015, T016, T017 can run in parallel (independent commands, no shared file)

---

## Parallel Example: User Story 1

```bash
# Launch all three test tasks together:
Task: "Write MapsConfigControllerIT asserting 403/200 behavior"
Task: "Write country-list.spec.ts for the Intl-derived country list"
Task: "Write address-autocomplete.service.spec.ts mocking the Google Maps SDK"

# T006, T007, and T010 can all run alongside the tests above — independent files:
Task: "Create MapsConfigDtos.java"
Task: "Create MapsConfigService.java"
Task: "Create country-list.ts"
```

---

## Implementation Strategy

### MVP First (and Only) Scope

This feature is a single P1 user story — there is no incremental multi-story delivery plan.
Complete Setup → User Story 1 → Polish, in order:

1. Complete Phase 1: Setup (T001, T002)
2. Complete Phase 2: User Story 1 (T003-T014) — test-first, backend before the frontend service
   that calls it, then the shared component last
3. **STOP and VALIDATE**: Run the checkpoint after T014 — T003-T005 pass, quickstart.md
   Scenarios 1-7 confirmed live
4. Complete Phase 3: Polish (T015-T019)

## Notes

- [P] tasks = different files, no dependencies
- [US1] label maps every Phase 2 task to the feature's single user story
- Verify T003/T004/T005 fail before implementing T006-T014
- This is the first feature since 011 to touch the backend — don't skip the backend test run (T015)
