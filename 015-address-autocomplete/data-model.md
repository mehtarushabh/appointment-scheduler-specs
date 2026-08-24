# Phase 1 Data Model: Address Autocomplete

No new entity, column, or migration is added or changed by this feature. Nothing described below
is a schema change.

## Existing value object, unchanged in shape: Address

The `Address` value object already collected on every clinic and person record keeps its existing
six fields — this feature changes only how they get filled in, never what is captured or how it is
stored:

| Field | Type | Change |
|---|---|---|
| `addressLine1` | text | Unchanged shape. Now the one field the user types into to trigger suggestions (FR-001). |
| `addressLine2` | text, optional | Unchanged. Gains a UI-only "(Optional)" placeholder (FR-011); still never set by a Google result (research.md #5). |
| `city` | text | Unchanged shape. Auto-filled when a suggestion is picked (FR-002). |
| `state` | text | Unchanged shape. Auto-filled when a suggestion is picked (FR-002). |
| `zip` | text | Unchanged shape. Auto-filled when a suggestion is picked (FR-002). |
| `country` | text | Unchanged column type and stored shape — still a plain string. Its **input mechanism** changes: a required dropdown listing every country (FR-010) rather than free text, sourced from the browser's native `Intl` API (research.md #4), storing the full country name (e.g., "United States"), not an ISO code. |

**Not backend-validated**: the backend does not check that a submitted `country` value belongs to
any fixed list (research.md #6) — the dropdown is a frontend-only constraint. Existing records
(e.g., "USA") are untouched (spec.md FR-009) and are not expected to exactly match the new
dropdown's full country names; this is a cosmetic difference between old and new data, not a
functional one.

## New, non-persisted runtime concept: the Maps API key

The Google Maps Platform API key the frontend uses to load the Maps JavaScript API is a
configuration value, not data:

- **Source of truth**: this backend's own configuration (`application.yml`,
  `appointment-scheduler.integrations.google-maps.api-key`), read once at startup by a small
  service (research.md #2) — never a database row.
- **Delivery**: served to the frontend by one new, authenticated `GET` endpoint
  (`contracts/maps-config-api.yaml`), fetched once per frontend session and cached in memory —
  never re-fetched per keystroke, never written back anywhere.

## New, non-persisted runtime concept: the autocomplete session

Google's predictions-then-details flow (research.md #3) is entirely a conversation between the
user's browser and Google's own servers:

- An `AutocompleteSessionToken` is created client-side when the user starts typing into Address
  line 1, used for that field's predictions calls and its one following place-details call, then
  discarded.
- This app's own backend is never involved in and never sees a prediction, a session token, or a
  place-details response — only the initial API key fetch (above) touches this app's backend at
  all. Nothing about a user's search-in-progress is ever persisted by this application.

## State transitions

None. This feature has no lifecycle/state machine of its own; it only changes how the existing,
already-stable `Address` value object's fields are populated during entry.
