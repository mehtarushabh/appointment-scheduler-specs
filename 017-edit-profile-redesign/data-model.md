# Phase 1 Data Model: Edit Profile Page Redesign

This feature adds exactly one new derived concept and touches no database schema — every field
shown anywhere on the redesigned Edit Profile page already exists (Feature 011's Section 1, Feature
016's Sections 2-5). See Feature 016's `data-model.md` for those entities and its "Derived concept:
Profile Completion Status" section for the five-way completeness rule this feature decomposes —
that rule is not repeated here, only broken apart and additionally exposed per section.

## Derived concept: Section Completion Status

Not a stored column anywhere, same as the aggregate status it's built from (research.md #1, citing
Feature 016 research.md #5) — a new `ProfileCompletionService.sectionCompletionStatus(patientId)`
computes, on every call, the same five checks Feature 016's `ProfileCompletionService.isComplete`
already performs, now returned individually instead of only combined:

```text
basicInformation  = biologicalSex != null AND personalPhone != null
emergencyContact  = emergencyContact exists AND contactFullName/relationship/primaryPhone all non-null
insurance         = patientDetails exists AND insuranceName/memberId/policyholderName/
                     policyholderRelationship/policyholderDateOfBirth/policyholderBiologicalSex all
                     non-null AND (groupId != null OR hasNoGroupNumber)
clinicalHistory   = clinicalHistorySummary exists AND personalMedicalHistory/familyMedicalHistory/
                     preferredPharmacyName all non-blank AND medicationsReviewed AND allergiesReviewed
consents          = for every currently-required document (Feature 016 research.md #7), a
                     ConsentRecord exists for that Patient with documentType matching and
                     documentVersion == that document's current version
```

`isFullyComplete()` on the returned value is `basicInformation AND emergencyContact AND insurance AND
clinicalHistory AND consents` — identical, field-for-field, to what `isComplete(patientId)` already
returned before this feature, so every existing caller of `isComplete` (in particular
`AppointmentService.book()`'s scheduling gate, Feature 016 FR-020) is unaffected. Recomputed fresh
on every call, same as the aggregate (Feature 016 research.md #5) — a section that was complete can
become incomplete again the moment its underlying data or requirements change, with no separate
re-flagging step, exactly as Feature 016's FR-021 already established for the aggregate.

**Shape** (`ProfileDtos.SectionCompletionStatus`, reused directly as both the service's return type
and the API response shape — research.md #2):

| Field | Type | Meaning |
|---|---|---|
| `basicInformation` | boolean | Section 1 fields (incl. Biological Sex/Personal Phone) complete |
| `emergencyContact` | boolean | Section 2 complete |
| `insurance` | boolean | Section 3 complete |
| `clinicalHistory` | boolean | Section 4 complete |
| `consents` | boolean | Section 5 — every currently-required document accepted at its current version |

## Entity relationship summary (delta)

`MyProfileResponse` (Feature 016) gains one new field, `sectionStatus: SectionCompletionStatus |
null` — populated for a Patient caller (mirroring how `insurance`/`emergencyContact`/
`clinicalHistory` are already populated only for a Patient), `null` for every other role. No new
table, column, or relationship. `PatientProfileView` (the clinic-staff read-only view) is
unchanged — this feature's UI only appears on the Patient's own Edit Profile page.

## Validation Rules Summary

None — this feature introduces no new writable field and no new validation. `SectionCompletionStatus`
is read-only, server-computed, never accepted in a request body.

## State Transitions

None beyond what Feature 016's aggregate Profile Completion Status already has (each section flag
transitions false→true independently as its own section is saved, and can transition back to false
if a requirement changes underneath it, per Feature 016 FR-021) — this feature only makes those
existing per-section transitions individually observable, it does not add a new one.
