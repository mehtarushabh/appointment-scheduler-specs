# Quickstart: Validating Edit Profile Page Redesign

A repeatable, manual validation checklist for this feature end-to-end. It does not duplicate the
design decisions in `research.md`/`data-model.md` or the contract in
`contracts/patient-profile-api.yaml` — it only documents how to run and check the result.

## Prerequisites

- Java 25 + Gradle wrapper (`./gradlew.bat`), matching `modules/appointment-scheduler-backend`
- Node.js + npm, matching `modules/appointment-scheduler-web-ui/package.json`
- PostgreSQL running locally with all migrations applied (through Feature 016's `V13` — this feature
  adds no migration)
- A seeded Patient with a partially-complete profile (some sections saved, some not), and a seeded
  Clinic Admin or Doctor for comparison in Scenario 5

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

## Scenario 1: Section list with completion checkmarks (User Story 1, FR-001/FR-002/FR-005)

1. Log in as the seeded Patient with a partially-complete profile and open Edit Profile.
2. **Expected**: a section list is shown (Basic Information, Emergency Contact, Insurance &
   Financial Responsibility, Clinical History & Health Intake, Legal Consents & Policy
   Acknowledgments) alongside a detail area showing one section's fields; Basic Information is
   selected by default (FR-004).
3. **Expected**: only the sections whose required fields are already fully filled in show a green
   checkmark; every other section shows none.

## Scenario 2: Switching sections shows only that section's fields (FR-003)

1. From Scenario 1, select a different section (e.g., Insurance).
2. **Expected**: the detail area now shows only Insurance's fields; Basic Information's fields are
   no longer visible anywhere on the page.
3. Select a third section, then select Insurance again.
4. **Expected**: Insurance's fields reappear with whatever was last saved for that section — nothing
   was lost by navigating away and back without saving in between.

## Scenario 3: A checkmark appears immediately after a section is completed (FR-006, SC-004)

1. Select a section that currently shows no checkmark and has at least one field still blank.
2. Fill in every required field for that section and save.
3. **Expected**: the save succeeds (same success confirmation as before this feature — FR-007), and
   the section list immediately shows a checkmark next to that section, with no page reload.

## Scenario 4: Unsaved changes are discarded when switching sections — adversarial (FR-008)

1. Select a section and change a field's value without saving.
2. Select a different section, then select the original section again.
3. **Expected**: the unsaved change from step 1 is gone — the field shows its last-saved value, not
   the edited-but-unsaved one. Nothing was silently saved.

## Scenario 5: A role with only one section sees no section list (User Story 2, FR-009/FR-010)

1. Log in as a Clinic Admin, Doctor, or System Admin and open Edit Profile.
2. **Expected**: their fields (first name, last name, email, date of birth, address, and — for a
   Doctor — specialty) appear directly under a "Basic Information" heading, with no section list
   alongside them.
3. Log in as a Patient again and confirm Basic Information appears as one entry in their section
   list (Scenario 1), now including Biological Sex and Personal Phone.

## Scenario 6: Every section complete — adversarial, checks nothing regressed (FR-012, SC-003)

1. Using the Patient from Scenario 3, complete every remaining section and accept both Section 5
   documents (same steps as Feature 016's quickstart Scenario 8).
2. **Expected**: every section in the list now shows a checkmark; whatever overall "profile
   complete" messaging Feature 016 already shows is unaffected by this feature.
3. Attempt to schedule an appointment as this Patient.
4. **Expected**: scheduling succeeds — this feature changed nothing about the scheduling gate
   (Feature 016 FR-020), only how the page leading up to it looks.
5. Using a REST client against `rest-api.http`'s `/me/profile` entry, confirm the response's
   `sectionStatus` object has every field `true` and matches the checkmarks seen in step 2 exactly.

## Scenario 7: Automated gates still pass

```bash
cd modules/appointment-scheduler-backend
./gradlew.bat test
```

```bash
cd modules/appointment-scheduler-web-ui
npm test
npm run stylelint
```

**Expected outcome**: `ProfileCompletionServiceTest`'s new `sectionCompletionStatus()` cases and
`ProfileControllerIT`'s new `sectionStatus` assertion pass, alongside every **existing** backend
test unmodified — in particular, every existing `profileComplete`/scheduling-gate assertion, proving
the aggregate value is unchanged even though it's now derived from `sectionStatus` internally. On
the frontend, `edit-profile.component.spec.ts`'s updated selection-based tests pass, alongside the
unmodified specs for `InsuranceSectionComponent`/`EmergencyContactSectionComponent`/
`ClinicalHistorySectionComponent`/`ConsentsSectionComponent` (their own contracts didn't change).
Stylelint reports no hardcoded-color violations in any new styling (the checkmark and selected-state
styling both reuse existing tokens — research.md #5).
