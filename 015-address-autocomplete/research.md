# Phase 0 Research: Address Autocomplete

## 1. Provider and JS integration: Google Maps Platform, loaded dynamically via `@googlemaps/js-api-loader`

- **Decision**: Use the Google Maps Platform **Places API** for address predictions and place
  details. Load the Maps JavaScript API script at runtime in the browser using Google's official
  `@googlemaps/js-api-loader` package (a small, promise-based script loader), rather than a static
  `<script>` tag in `index.html`.
- **Rationale**: The user explicitly chose Google Maps API. A static `<script>` tag would require
  baking the API key into the built frontend at build time; loading it dynamically, once the key
  has been fetched from the backend (research.md #2), keeps the key out of source control and out
  of the frontend build artifact entirely, matching spec.md's Assumption that credential handling
  is a planning-level detail. `@googlemaps/js-api-loader` is Google's own maintained package for
  exactly this dynamic-load scenario and returns a promise once `window.google.maps` is ready,
  which is simpler and less error-prone than hand-rolling script-tag injection and load-event
  listening.
- **Alternatives considered**: A static `<script>` tag with a build-time key — rejected because it
  can't honor "the backend supplies the key to the frontend" at runtime. Hand-rolled dynamic
  `<script>` injection without the loader package — rejected as unnecessary reinvention of a
  well-maintained, official, single-purpose package (Constitution Principle VI).

## 2. Key delivery: a new small, authenticated backend endpoint, fetched once per session

- **Decision**: Add one new endpoint, `GET /api/v1/config/maps-api-key`, returning
  `{ "apiKey": string }`. It requires standard authentication (any logged-in role — no role
  restriction), matching every screen that collects an address today, all of which already sit
  behind a route guard (`app.routes.ts`: `clinics/new` requires `SYSTEM_ADMIN`, `clinic-admins/new`
  /`doctors`/`patients`/`clinic-settings` require `CLINIC_ADMIN`, `edit-profile` requires any
  authenticated role). A new frontend service fetches this once (the first time an address form
  needs it) and caches the value in memory for the session — never on every keystroke.
- **Rationale**: This is the concrete mechanism behind the spec's "the backend can supply the key
  to the frontend." A Google Maps JS API key is not a secret in the traditional sense — Google's own
  guidance is to protect it via HTTP referrer restrictions configured in Google Cloud Console, not
  via secrecy, since any client-side use necessarily exposes it in the browser. Supplying it from
  the backend still achieves the goal the user actually wants: the key lives in one place
  (`application.yml`/environment config on the server), never checked into the frontend's source or
  build output, and can be rotated without a frontend rebuild. Requiring authentication matches
  every consumer of this feature today (research confirmed no address form is reachable while
  logged out) and avoids introducing this API's only unauthenticated endpoint.
- **Alternatives considered**: A fully public/unauthenticated config endpoint — rejected as an
  unnecessary exception to this API's otherwise fully authenticated surface, for no benefit since
  every real caller is already logged in. Proxying every autocomplete keystroke through the backend
  (backend calls Google server-side, frontend never touches a key at all) — rejected as slower
  (every keystroke pays a round trip to this app's own backend in addition to Google's), and it's
  not what the user asked for; the user's own words ("the backend can supply the key to the
  frontend") describe key delivery, not full request proxying.

## 3. Places integration surface: classic `AutocompleteService` + session tokens + `PlacesService.getDetails()`, rendered through Angular Material's own `MatAutocomplete`

- **Decision**: Use `google.maps.places.AutocompleteService.getPlacePredictions()` to fetch text
  predictions as the user types into Address line 1, paired with one
  `google.maps.places.AutocompleteSessionToken` per autocomplete interaction (created when the user
  starts typing, discarded after they pick a suggestion or abandon the field). When the user picks
  a prediction, call `google.maps.places.PlacesService.getDetails()` with that prediction's
  `place_id` and the same session token, requesting `address_components`, then map those components
  into this app's existing `AddressFormValue` shape (research.md #5). Render the suggestion list
  itself using Angular Material's own `MatAutocomplete`/`mat-option`, populated from the predictions
  — not Google's own Autocomplete widget or its newer `PlaceAutocompleteElement` web component.
- **Rationale**: Session tokens are Google's documented, recommended way to bundle a
  predictions-then-details round trip into one billed session instead of being billed per call —
  directly relevant given this feature's whole purpose is a live, per-keystroke predictions flow.
  Rendering suggestions through `MatAutocomplete` keeps the dropdown's look, keyboard navigation,
  and interaction pattern identical to the rest of this Angular Material application, rather than
  introducing a second, differently-styled autocomplete widget with its own shadow-DOM UI and
  "powered by Google" footer — the same reasoning this project already applied to standardizing on
  one icon library (Constitution, Reusable Design & Engineering Standards).
- **Alternatives considered**: Google's newer `PlaceAutocompleteElement` — rejected because it
  renders its own opinionated, harder-to-restyle UI, breaking visual consistency with the rest of
  the app's Material design. Calling predictions without a session token — rejected as needlessly
  more expensive; session tokens are a no-cost, drop-in way to reduce billed calls.

## 4. Country dropdown data source: a small hardcoded list of ISO codes, with names from the browser's native `Intl.DisplayNames`

- **Decision**: Populate the country dropdown from a small, static array of ISO 3166-1 alpha-2
  codes (`shared/country-list.ts`), mapped through `Intl.DisplayNames` to render each code as its
  human-readable name (e.g., "United States"), computed once and cached — not a new npm package,
  and not hardcoded display names.
- **Rationale**: `Intl.supportedValuesOf()` only covers `calendar`/`collation`/`currency`/
  `numberingSystem`/`timeZone`/`unit` — there is no `"region"` key, so it cannot enumerate country
  codes at all (an incorrect assumption in this decision's first pass, caught during
  implementation; see the corrected alternatives below). `Intl.DisplayNames` *is* real and correct
  for turning a known code into a localized name, so it's kept for exactly that part. The codes
  list itself changes only rarely (at most a handful of times per decade), so a small static array
  is a proportionate, low-maintenance choice (Constitution Principle VI) rather than a dependency
  whose only job is data this stable.
- **Alternatives considered**: `Intl.supportedValuesOf('region')` (this decision's original,
  incorrect plan) — doesn't exist; there is no native way to enumerate ISO region/country codes,
  only to look up a display name for one you already have. A country-list npm package — rejected
  as an unneeded dependency for ~249 rarely-changing string codes Constitution Principle VI already
  discourages introducing a package for.

## 5. Mapping Google's `address_components` onto this app's existing `AddressFormValue`

- **Decision**: `street_number` + `route` → Address line 1; `locality` → City;
  `administrative_area_level_1` (long name) → State; `postal_code` → Zip; `country` (long name,
  e.g., "United States") → Country. Address line 2 is never set from a Google result — Google's
  results don't reliably return unit/suite/apartment numbers, matching spec.md's existing Edge
  Case — the user must add or keep it themselves, and any value already there is preserved
  (FR-003).
- **Rationale**: This is the most direct field-for-field mapping between what Google's Place
  Details response actually returns and the six fields this app already collects (data-model.md);
  no new field is introduced on either side.
- **Alternatives considered**: None — this is a direct mapping, not a design choice with
  meaningfully different options.

## 6. No new backend validation of the country value

- **Decision**: The backend does not validate that a submitted `country` value belongs to any
  fixed list. The dropdown (FR-010) is a frontend-only constraint.
- **Rationale**: Every caller capable of submitting an address is already an authenticated user of
  this application's own UI, not the general public; the dropdown already prevents a normal user
  from ever submitting a free-text country value. Adding server-side enum validation would be
  pure defense-in-depth against a caller bypassing the UI to hit the API directly — the kind of
  complexity Constitution Principle VI says must be justified against this project's own assessed,
  low-threat risk profile, not applied by default. Existing already-saved records (e.g., "USA")
  are untouched by this feature (spec.md FR-009) and are not expected to exactly match the new
  dropdown's full country names going forward; this is a cosmetic inconsistency for old data only,
  not a functional problem.
- **Alternatives considered**: A backend enum/allow-list check on `country` — rejected per the
  rationale above; can be revisited if a real need for it emerges later.

## 7. Suggestion request pacing

- **Decision**: Debounce Address line 1 keystrokes (~300ms of no further typing) before requesting
  new predictions, and skip requesting predictions at all below a small minimum input length
  (3 characters).
- **Rationale**: Directly serves SC-001 ("sees relevant suggestions within a couple of seconds of
  pausing while typing") and avoids firing a billed Google request on every keystroke of a fast
  typist — the same reasoning already applied to this app's date/status shared-utility conventions
  of doing the simple, direct thing rather than something more elaborate than the need calls for.
- **Alternatives considered**: Requesting predictions on every keystroke with no debounce —
  rejected as unnecessarily costly and not meaningfully more responsive given SC-001's own
  "couple of seconds" bar.
