# Phase 0 Research: Doctor Professional Details

Builds directly on `appointment-scheduler-specs/022-role-details-endpoints`, which introduced
`GET/PATCH /me/doctor-details` and the `doctor_details` table (itself introduced even earlier, in
feature 011/006-era work, holding only `specialty` until now). This feature reuses that endpoint,
that table, and that panel's whole-section-replace discipline rather than re-deriving any of it.

## 1. Where the three new fields live

**Decision**: Add `professional_bio`, `npi_number`, `state_license_number` as three new, nullable
columns directly on the existing `doctor_details` table, exposed through the existing
`DoctorDetailsResponse`/`UpdateDoctorDetailsRequest` records alongside `specialty`. One migration
(`V18`), no new table, no new endpoint, no new controller.

**Rationale**: `doctor_details` already exists specifically to hold "this Doctor's own profile
fields, growing independently of every other role's" (022-role-details-endpoints research.md #5,
citing the original 011-era doc comment on `DoctorDetails`). These three fields are exactly that —
more of the same kind of data `specialty` already is, on the same row, editable by the same
person, through the same endpoint. Creating a second table or a second endpoint for "more Doctor
profile fields" would fragment one entity's data across two rows/endpoints for no reason
(Constitution Principle VI).

**Alternatives considered**: A new `doctor_credentials` table with its own endpoint — rejected as
unwarranted fragmentation; nothing about these three fields' access pattern, ownership, or
lifecycle differs from `specialty`'s.

## 2. Whole-section-replace still works for four fields with independent no-clobber behavior

**Finding**: `UpdateDoctorDetailsRequest` today does a whole-section replace — every PATCH resends
`specialty` in full, matching every other role-detail write's convention
(022-role-details-endpoints research.md #5). Patient's own multi-field sections (Insurance,
Emergency Contact) already prove this pattern handles more than one field per section correctly:
the panel's form is pre-filled with every current value on load, so "update only one field and
save" naturally resends the other fields' unchanged values in the same request — nothing is lost,
because the user never has to blank out fields they aren't touching.

**Decision**: Keep `UpdateDoctorDetailsRequest` as a single whole-section-replace request, now
carrying all four fields. `ProfessionalDetailsSectionComponent`'s form is pre-filled with all four
current values (via the same `ngOnChanges` pattern `SpecialtySectionComponent` already uses), so
spec.md's Acceptance Scenario 3 (update NPI Number only, Professional Bio and State License Number
unaffected) is satisfied by the panel always submitting its own current form state — not by a
per-field PATCH.

**Alternatives considered**: A separate PATCH per new field (matching how Patient's Personal Phone
got its own small endpoint in 022-role-details-endpoints) — rejected: Personal Phone got its own
endpoint specifically because it didn't fit any of Patient's four *existing* multi-field sections
(022-role-details-endpoints spec.md). Here, all four fields belong to the same one section that
already exists for exactly this Doctor-owns-this-data purpose — there's no existing section they'd
be bolted onto awkwardly, so no reason to fragment the write path.

## 3. `specialty` stays required; the three new fields are genuinely optional

**Finding**: `specialty` is `@NotBlank` today (has been since it was collected at Doctor
onboarding, long before 022-role-details-endpoints). Jakarta Bean Validation's `@Pattern`/`@Size`
constraints already treat `null` as valid by default (they only fire against a non-null value) —
the standard, idiomatic way to express "validate the format when present, but don't require
presence."

**Decision**: `specialty` keeps its existing `@NotBlank`. The three new fields get only
presence-independent format constraints (`@Pattern` for NPI Number, `@Size` for Professional Bio
and State License Number) and no `@NotBlank`/`@NotNull` — satisfying spec.md FR-003 (all three
optional) without a custom validator.

## 4. NPI Number format

**Decision**: `@Pattern(regexp = "\\d{10}")` — exactly 10 numeric digits, matching spec.md's
Assumptions (the National Provider Identifier is a CMS/NPPES-standardized 10-digit number). No
checksum/registry validation — format only, per spec.md's explicit scope boundary.

## 5. Column types

**Decision**: `professional_bio TEXT` (Postgres's idiomatic type for open-ended free text; the
2000-character cap from spec.md FR-006 is enforced at the application layer via `@Size`, not a
`VARCHAR` limit, so the exact cap can change later without a schema migration).
`npi_number VARCHAR(10)` (the format is fixed-length by definition, so the column itself doubles
as a coarse backstop). `state_license_number VARCHAR(50)` (matching spec.md FR-007's application-
layer cap).

## 6. `ProfessionalDetailsSectionComponent` rename

**Finding**: `SpecialtySectionComponent`/`specialty-section.component.*`/`app-specialty-section`
is referenced in exactly 5 files today (verified by direct search, not assumed): the component's
own `.ts`/`.spec.ts`/`.html` in `doctor-profile/specialty-section/`, plus
`edit-profile.component.ts`/`.html` (`.spec.ts` also references it, for its test double).

**Decision**: Rename the directory and component to `professional-details-section`/
`ProfessionalDetailsSectionComponent`/`app-professional-details-section` — the panel now covers
Specialty, Professional Bio, NPI Number, and State License Number, so its old name would actively
mislead a future reader into thinking it's specialty-only (Constitution Principle VI naming
clarity). The rename's blast radius is small and mechanical (5 files, all already enumerated),
not a structural change.

**Alternatives considered**: Leaving the name as `SpecialtySectionComponent` and just adding
fields — rejected: the whole point of Principle VI's naming-clarity rule is that a name should
tell the truth about what it contains; "specialty section" containing an NPI number and a license
number fails that test.
