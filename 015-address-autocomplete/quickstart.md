# Quickstart: Validating Address Autocomplete

This guide is a repeatable, manual validation checklist for confirming address autocomplete works
end-to-end. It does not duplicate the design decisions in `research.md`/`data-model.md` — it only
documents how to run and check the result.

## Prerequisites

- Node.js + npm, matching `modules/appointment-scheduler-web-ui/package.json`'s `packageManager`
- A real Google Maps Platform project with the **Places API** and **Maps JavaScript API** enabled,
  and an API key for it (unrestricted or restricted to `localhost` for local manual testing —
  automated tests never call Google for real; they mock the SDK, per `plan.md`'s Testing section)
- That key set as `appointment-scheduler.integrations.google-maps.api-key` in
  `modules/appointment-scheduler-backend/src/main/resources/application.yml` (or a local override)
  before starting the backend
- A login for any role — every address-collecting screen sits behind authentication (research.md #2)

## Setup

```bash
cd modules/appointment-scheduler-backend
./gradlew.bat bootRun
```

```bash
cd modules/appointment-scheduler-web-ui
npm install
npm start
```

**Reminder**: stop both dev servers once validation is complete — do not leave them running in the
background, per the project's Development Workflow & Quality Gates.

## Scenario 1: Suggestions appear as you type (Acceptance Scenarios 1, 7)

1. Open any address form (e.g., Edit Profile) and start typing a real street address into
   **Address line 1**.
2. Confirm a list of matching suggestions appears below the field after a few characters, and
   narrows further as you keep typing.

## Scenario 2: Picking a suggestion fills in every field (Acceptance Scenario 2)

1. From the suggestions shown in Scenario 1, click one.
2. Confirm Address line 1, City, State, Zip, and Country are all filled in to match the selection.

## Scenario 3: Edits after picking a suggestion are kept (Acceptance Scenario 3)

1. After Scenario 2, change any field (e.g., correct the city).
2. Confirm your edit stays — it is not overwritten by the system.

## Scenario 4: Manual entry always works (Acceptance Scenarios 4, 5)

1. Type an address unlikely to match any suggestion (e.g., a made-up street name). Confirm you can
   still type a complete address by hand and submit the form.
2. Simulate the suggestion source being unavailable (e.g., block `maps.googleapis.com` in your
   browser's dev tools, Network tab). Confirm the Address line 1 field still works as a plain text
   input and the form can still be completed and submitted manually.

## Scenario 5: Country is first, required, and pick-only (Acceptance Scenario 6)

1. Open any address form and confirm the **Country** field is the first field shown, above Address
   line 1.
2. Confirm it is a dropdown — clicking it opens a list covering every country — and that there is
   no way to type a country directly into it.
3. Confirm the form cannot be submitted without a country selected.

## Scenario 6: Address line 2 shows it's optional (Acceptance Scenario 8)

1. On an empty address form, confirm the **Address line 2** field's placeholder text indicates it
   is optional.

## Scenario 7: The same behavior applies everywhere (FR-007, SC-004)

1. Repeat Scenario 1 or 5 on at least two other address forms — for example, the Add Doctor dialog
   and Clinic settings — and confirm the experience is identical to Edit Profile's.

## Scenario 8: Automated gates still pass

```bash
cd modules/appointment-scheduler-web-ui
npm test
npm run stylelint
```

```bash
cd modules/appointment-scheduler-backend
./gradlew.bat test
```

**Expected outcome**: the new frontend service/country-list unit tests pass, alongside the updated
`address-form.component.spec.ts` cases and the full existing frontend suite, unchanged. The new
`MapsConfigControllerIT` passes on the backend (this is the first feature since 011 to change the
backend, so — unlike 012-014 — a backend test run is required this time). Stylelint reports no
violations in any new styling for the country dropdown or suggestion list.
