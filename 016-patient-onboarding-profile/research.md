# Phase 0 Research: Patient Onboarding & Profile Completion

All items below were decided from the spec (including all three Clarifications), the project
constitution, and direct inspection of the existing backend/frontend codebases — none require
external NEEDS CLARIFICATION follow-up.

## 1. Biological Sex / Personal Phone live on `users`, not a new per-role table

- **Decision**: Add two nullable columns directly to the existing `users` table —
  `biological_sex` and `personal_phone` — rather than a new `patient`-scoped extension table.
- **Rationale**: Feature 011 established a real precedent (research.md #3/#4 there): a field goes
  into its own per-role table when it's genuinely **role-exclusive** (Doctor's `specialty`,
  Patient's insurance). Biological Sex and Personal Phone are different in kind — the spec places
  them inside **Section 1 (Demographics & Contact Info)**, the same section as `firstName`,
  `lastName`, `dateOfBirth`, and `address`, all four of which already live directly on `users`.
  Splitting 2 of Section 1's 6 fields into a separate table purely because they happen to be
  *populated later, by the patient rather than the Clinic Admin* (FR-007) would conflate "who
  fills this in and when" with "where the data structurally belongs" — the same section's fields
  shouldn't live in two different places for that reason alone. Both columns are nullable because
  a Patient account can exist with them unset until the patient supplies them post-login (FR-009).
- **Alternatives considered**: A `patient_details`-style dedicated table for these two fields,
  mirroring Doctor/Patient's existing role-exclusive tables — rejected because these fields are not
  role-exclusive in the same sense (they're part of the universal Section 1 shape; FR-007 only
  changes *who* populates them and *when*, not their structural home) and splitting a section
  across two storage locations adds a join for no modeling benefit (Constitution Principle VI).

## 2. Section 3 (Insurance) extends Feature 011's existing `patient_details` table

- **Decision**: `patient_details` (already shipped in Feature 011: `user_id` PK/FK,
  `insurance_name`, `group_id`, `member_id`, all nullable) gains four new nullable columns —
  `policyholder_name`, `policyholder_relationship`, `policyholder_date_of_birth`,
  `policyholder_biological_sex` — plus one boolean, `has_no_group_number` (see research.md #6).
  The three existing columns are **reused as-is**, with no rename: `insurance_name` = Insurance
  Payer Name, `member_id` = Policy/Member ID, `group_id` = Group Number — the same concepts the
  spec now asks for, just not yet given a policyholder context.
- **Rationale**: This is a direct extension of prior work, not a parallel structure — Constitution
  Principle I requires research.md to cite the earlier decision it builds on, and this is it:
  Feature 011's `patient_details` table and its `PatientDetailsRepository`/`ProfileService`
  lookup-by-`findById(userId)` pattern are reused unchanged. Renaming the three existing columns to
  match the new spec's vocabulary more closely (e.g., `insurance_name` → `insurance_payer_name`)
  was considered and rejected — it would touch already-shipped, already-tested code for a
  cosmetic-only gain.
- **Alternatives considered**: A brand-new `patient_insurance` table superseding `patient_details`
  — rejected as needless duplication of a table that already models exactly this concept; two
  sources of truth for a Patient's insurance data is exactly what Constitution Principle IV's
  schema-governance intent warns against.

## 3. Sections 2 and 4 are new, dedicated tables — following Feature 011's role-exclusive-table pattern

- **Decision**: `emergency_contacts` (Section 2) and three tables for Section 4 —
  `clinical_history_summaries` (1:1 narrative + pharmacy + two "reviewed" flags, research.md #7),
  `medications` (1:many), `allergies` (1:many) — are new tables, each `user_id`-scoped like
  `patient_details`/`doctor_details`. A Patient may have zero rows in any of them until they save
  that section for the first time.
- **Rationale**: These are genuinely new, Patient-exclusive concepts with no pre-existing consumer
  to stay compatible with — the same condition Feature 011 research.md #4 used to justify
  `patient_details` as a standalone table with no relationship wired from `User`. The same
  reasoning applies here: a direct repository lookup from the owning service, no unused
  relationship added to `User.java`.
- **Alternatives considered**: Folding Emergency Contact and the Clinical History narrative fields
  into `patient_details` directly (fewer tables) — rejected because they are conceptually distinct
  records (a contact person; a free-text health summary) with their own natural key, and because
  `patient_details` growing into a catch-all for every future Patient-only concept is exactly the
  kind of table Constitution Principle VI's simplicity guidance and Feature 011's per-concept
  precedent both argue against.

## 4. Migration grouping: five migrations, each one coherent purpose

- **Decision**: `V9__add_biological_sex_and_personal_phone_to_users.sql`,
  `V10__extend_patient_details_for_insurance_policyholder.sql`,
  `V11__create_emergency_contacts_table.sql`, `V12__create_clinical_history_tables.sql` (all three
  Section 4 tables together), `V13__create_consent_records_table.sql`. All new/altered columns are
  nullable (or default `FALSE` for the two boolean flags) — no `NOT NULL` additions to existing
  rows, so no backfill is needed anywhere.
- **Rationale**: Constitution Principle IV requires each migration scoped to "exactly one coherent
  purpose." Grouping Section 4's three tables into one migration mirrors the existing precedent
  set by `V1__init_schema.sql`, which created `clinics`, `users`, and
  `clinic_patient_associations` together as one foundational, tightly-related unit — Section 4's
  three tables are exactly that kind of single coherent purpose (they ship together, are read
  together, and only make sense together). Sections 1, 3, 2, and 5 each touch a different existing
  table or introduce a genuinely separate concept, so they stay in their own migrations.
- **Alternatives considered**: One giant migration for the whole feature — rejected outright,
  clearly violating Principle IV's one-purpose-per-migration rule; one migration per individual
  column/table with no grouping — rejected as excessive fragmentation with no benefit, given `V1`'s
  own precedent for grouping tightly-coupled tables.

## 5. Profile completeness is computed fresh on every check — never stored

- **Decision**: A new `ProfileCompletionService.isComplete(UUID patientId)` recomputes
  completeness from current data and current requirements on every call. No `is_complete` column
  is added anywhere.
- **Rationale**: This is a direct application of this project's own Backend/API Standards
  ("A value MUST be derived fresh on read by default; pre-materializing or caching it is an
  optimization that MUST be justified by a measured need — a cache is a staleness/invalidation
  liability before it is anything else"). It also happens to make FR-021 (re-flagging previously
  complete patients when a requirement changes) essentially free: because completeness is never
  cached, the very next time anyone checks it — the patient logging in, or `AppointmentService.book`
  running its guards — it is automatically evaluated against whatever is *currently* required, with
  no batch job, scheduled task, or migration-triggered re-flagging step needed at all.
- **Alternatives considered**: A stored `profile_status` column updated on every write and by a
  migration-triggered batch re-flag whenever requirements change — rejected as the exact
  staleness/invalidation liability the constitution's standard warns against, and as materially
  more moving parts for identical observable behavior.

## 6. "Required if applicable" fields get an explicit not-applicable flag, not a null check alone

- **Decision**: `patient_details.has_no_group_number BOOLEAN NOT NULL DEFAULT FALSE` — Section 3 is
  satisfied for Group Number when either `group_id IS NOT NULL` or `has_no_group_number = true`.
  The same pattern is used for Section 4's list-type fields: `clinical_history_summaries` gets
  `medications_reviewed BOOLEAN NOT NULL DEFAULT FALSE` and `allergies_reviewed BOOLEAN NOT NULL
  DEFAULT FALSE`, each flipped to `true` the first time the Patient saves that list — whether they
  added entries or explicitly saved an empty list ("none").
- **Rationale**: FR-014 and FR-015 both require the Patient to be able to explicitly declare "not
  applicable" or "none" and have that count as complete. Without an explicit flag, an empty
  `medications` list is indistinguishable from "the Patient hasn't gotten to this part yet" —
  exactly the ambiguity that would make FR-019's completeness computation wrong (either falsely
  blocking a Patient with genuinely no medications, or falsely marking complete a Patient who
  simply hasn't visited that field). The free-text fields (personal/family medical history,
  preferred pharmacy) don't need this treatment: a non-blank string (even "None") is itself an
  unambiguous confirmation signal, so no extra flag is needed there.
- **Alternatives considered**: Treating an empty list as automatically "complete" — rejected as
  making the medications/allergies part of Section 4 a no-op that can never actually block
  completion, contradicting FR-015's explicit "must be able to indicate none" requirement (which
  only makes sense if "haven't said yet" and "said none" are distinguishable states).

## 7. Required Section 5 documents are a small code-level list; body text lives in versioned Markdown files, not the enum

- **Decision**: `ConsentDocumentType` (enum) carries only metadata — type identity, display title,
  and the current-version string per document — not a database table an operator could edit at
  runtime. The actual document **body text** is not embedded in that enum either: each version gets
  its own Markdown file under `modules/appointment-scheduler-backend/src/main/resources/consent-
  documents/` (`consent-to-treat-v1.md`, `npp-v1.md`), read via Spring's classpath resource loading
  (`ResourceLoader`/`ClassPathResource`), never a Java string literal. A new endpoint, `GET
  /api/v1/consent-documents/{documentType}?version=` (version optional, defaults to that type's
  current version), serves the content on demand — it is **not** inlined into `GET /me/profile`'s
  `consentStatuses`, which stays a lightweight status summary. A version's file is **never deleted
  or overwritten** once published; a version bump adds a new file alongside the old one.
- **Rationale**: The spec is explicit that document content is placeholder-only for now and will be
  revisited in a future spec; there is no current requirement for anyone to manage document
  *versions* without a deploy, so a database-editable table is still unwarranted (Constitution
  Principle VI — see the now-superseded rationale below, which still holds for *why not a table*).
  But body text is multi-paragraph prose, not a short label — a Java string constant (even a text
  block) would mix long-form content with code and make the actual legal text hard to review as a
  document. A Markdown file under `resources/` keeps content and code separate, is trivial to
  replace wholesale when the real legal text arrives (a future spec's only change, with no Java
  touched), and is naturally diffable/reviewable as its own artifact. Never deleting an old
  version's file is what makes FR-017's audit record actually useful in practice: a patient's
  `ConsentRecord.documentVersion` is otherwise just a string with nothing to point back to. Serving
  content from its own endpoint rather than inlining it keeps `GET /me/profile` — read on every
  profile-page load — from carrying two full legal documents' worth of text on every request when
  the Patient is usually not actively viewing either one.
- **Alternatives considered**: A `required_consent_documents` reference table seeded by migration —
  still rejected as unrequested, deploy-avoiding infrastructure for a runtime-editing need that
  doesn't exist yet. Body text as a Java text block inside the enum — rejected as mixing long-form
  content with code and making a future full-text replacement touch Java instead of just the
  content file. Inlining body text into `MyProfileResponse.consentStatuses` — rejected as bloating
  the general profile read with content most callers of that endpoint don't need on that request.
  Deleting/overwriting a version's file on bump — rejected as silently destroying the ability to
  show what a patient actually agreed to, undermining the record FR-017 exists to keep.

## 8. Signature capture: a typed full name, not a drawn/canvas signature

- **Decision**: `consent_records.signature_text` stores a typed full name the Patient enters to
  accept a document. No drawing/canvas signature-pad UI is built.
- **Rationale**: A repo-wide search found no signature-pad, canvas, or PDF-annotation dependency
  anywhere in `appointment-scheduler-web-ui`; introducing one would be a new dependency for a single
  low-stakes field. The spec's own technical detail explicitly offers "a typed string hash" as an
  acceptable alternative to a drawn Base64 image, so choosing the simpler of the two options the
  requester already sanctioned is a direct application of Constitution Principle VI's proportionate-
  complexity guidance for a system explicitly assessed as low-threat-profile, not an unrequested cut
  corner.
- **Alternatives considered**: A drawn signature captured as Base64 SVG/PNG via a canvas library —
  rejected as unneeded complexity (a new frontend dependency, more test surface) for what the spec
  itself treats as an equally acceptable, simpler alternative.

## 9. `ip_address`/`user_agent` are captured server-side, never accepted from the client

- **Decision**: `POST /api/v1/me/profile/consents` does not accept `ipAddress`/`userAgent` in its
  request body. The controller reads them from the incoming `HttpServletRequest`
  (`getRemoteAddr()`/`getHeader("User-Agent")`) at the moment of acceptance.
- **Rationale**: These two fields exist specifically to produce a trustworthy audit record (FR-017)
  — accepting them as client-supplied JSON would let any caller fabricate them, defeating the
  purpose of recording them at all. Capturing them from the request itself is both simpler (no
  extra request fields) and the only version of this record actually worth keeping immutably.
- **Alternatives considered**: None — trusting client-supplied audit fields was never a real option
  for a record whose entire purpose is evidentiary.

## 10. Visibility (FR-024): a new, purpose-built read-only endpoint and DTO — not a reuse of `MyProfileResponse`

- **Decision**: `GET /api/v1/clinics/me/patients/{patientId}/profile` (Clinic Admin + Doctor,
  clinic-scoped) returns a new `PatientProfileView` DTO — its own type, not `MyProfileResponse`
  reused or branched by caller role.
- **Rationale**: Constitution Principle II is explicit: "Response payloads MUST be purpose-built per
  consumer: add a narrower endpoint and DTO for a caller with different needs rather than branching
  one endpoint's response shape by caller role." A Patient's own profile view (read/write, includes
  things like which fields are still outstanding for *them* to fill in) and a clinic staff member's
  view of someone else's profile (strictly read-only, clinic-scoped, no self-editing affordances)
  are different consumers with different needs even though much of the underlying data overlaps.
- **Authorization**: A new `PatientProfileAccess.requireClinicStaffAssociatedWith(principal,
  patientId, associationRepository)` static helper in `common/`, mirroring the existing
  `ClinicPatientAccess`/`ClinicAccess` pattern exactly (same package, same static-helper shape) —
  allows a caller whose role is `CLINIC_ADMIN` or `DOCTOR` and whose own `clinicId` has a
  `ClinicPatientAssociation` with the target patient; denies everyone else. This is the one
  centralized place this authorization rule is checked, per Constitution Principle II's
  centralized-authorization requirement — not inlined in the controller.
- **Alternatives considered**: Branching `GET /me/profile`'s response by an added `patientId` query
  parameter — rejected outright as exactly the anti-pattern Principle II names; reusing
  `ClinicPatientAccess` as-is — rejected because it authorizes "Clinic Admin of X OR the Patient
  themselves," not "Clinic Admin OR Doctor of X," a distinct combination this feature needs.

## 11. Onboarding: a new, narrower `PatientOnboardingRequest`, `UserOnboardingRequest` left untouched

- **Decision**: A new record, `PatientOnboardingRequest(email, firstName, lastName, dateOfBirth,
  address)`, is used for `POST /api/v1/clinics/me/patients` — only `email` is annotated
  `@NotBlank @Email`; the other four fields carry no Bean Validation annotation and are validated
  conditionally in `PatientService` (required together only when no existing Patient matches the
  email; ignored/optional when linking an existing match). `UserOnboardingRequest` — shared by
  Doctor and Clinic Admin onboarding — is completely unchanged, keeping all four fields
  unconditionally required exactly as today.
- **Rationale**: Per the resolved clarification, this feature's email-first flow and its relaxed
  field requirements apply to Patient onboarding only (FR-007). Reusing `UserOnboardingRequest` and
  loosening its annotations would leak Patient-only behavior into Doctor/Clinic Admin onboarding's
  shared DTO; a distinct, narrower request type for the one flow that actually changed is the
  direct application of Principle II's purpose-built-per-consumer rule, and matches this codebase's
  existing single-record-per-file convention for onboarding request types (`UserOnboardingRequest`,
  `AddressDto`).
- **Alternatives considered**: Making every field on `UserOnboardingRequest` optional and moving
  the requiredness check into every caller's service — rejected as needlessly weakening validation
  for Doctor/Clinic Admin onboarding, which has no reason to change.

## 12. Email lookup is a new `GET`, and reuses — not duplicates — the existing match/reject logic

- **Decision**: `GET /api/v1/clinics/me/patients/lookup?email=` (Clinic Admin only) returns `200`
  with `UserResponse` if the email matches an existing Patient, `404` if it matches no account at
  all, and `409` (same message as today's onboarding conflict) if it matches an existing
  non-Patient account. `PatientService` gets a small private helper,
  `findExistingPatientOrValidate(email)`, extracted from the existing inline logic in
  `onboardOrLinkPatient` and now shared by both this new endpoint and the (modified) onboarding
  call.
- **Rationale**: FR-006's "reject and explain" behavior already exists as of Feature 001/006 — this
  feature's new requirement is *when* that check runs (immediately after the Clinic Admin types the
  email, not after they've filled a whole form), not what the check does. Extracting a shared
  helper avoids duplicating the exists-by-email-and-check-role logic in two call sites.
- **Alternatives considered**: A response wrapper like `PatientLookupResponse { found, patient }`
  instead of plain HTTP status codes — rejected as an unnecessary indirection when `200`/`404`/`409`
  already map directly and unambiguously onto the three cases the frontend needs to branch on.

## 13. Scheduling gate: one more guard in `AppointmentService.book`, reusing `ForbiddenException`

- **Decision**: `AppointmentService.book()` gains one more sequential guard, placed after the
  existing clinic-association check: `if (!profileCompletionService.isComplete(patientId)) throw new
  ForbiddenException("Your profile must be fully complete before you can schedule an
  appointment.");`. No new exception type is introduced.
- **Rationale**: `book()` already throws `ForbiddenException`/`BadRequestException`/
  `NotFoundException`/`ConflictException` as a sequence of preconditions, all mapped by the existing
  `GlobalExceptionHandler`'s generic `ApiException` handler. An incomplete profile is exactly this
  kind of precondition failure — reusing the existing exception type is the proportionate choice
  (Constitution Principle VI) over adding a single-use exception class for one more 403 case.
- **Alternatives considered**: A new `IncompleteProfileException` subtype — rejected as unneeded
  ceremony; the existing generic `ApiException`/`ForbiddenException` handling already produces the
  correct structured error response with a clear message.

## 14. Frontend: Sections 2-5 live on `EditProfileComponent`, below Section 1, as an accordion — not a separate page

- **Decision**: `EditProfileComponent` is extended with the two new Section 1 fields (Biological
  Sex, Personal Phone — rendered only when `isPatient()`, same conditional pattern already used for
  `specialty` today) and, immediately below Section 1's form, an accordion hosting Sections 2
  through 5 as independent, expandable panels (Angular Material's `MatExpansionPanel` — already
  part of the existing `@angular/material` dependency, previously unused anywhere in this app, so no
  new package), each with its own save action and its own completion indicator, matching FR-012's
  "any order, independently savable" model. There is no separate "Patient Profile" route or nav
  item — "Edit Profile" (reached from the existing account menu, as it already was for every role)
  is the one destination a Patient uses to complete their entire profile. Doctor's Coming-Soon
  `doctor/patients` route is still replaced with a real patient list + a read-only profile view
  (FR-024), reusing `PatientListComponent`'s row-expansion pattern — that part of the original
  decision is unchanged.
- **Rationale**: Sections 2-5's section components (Insurance, Emergency Contact, Clinical History,
  Consents) are themselves small and independently testable regardless of what hosts them — the
  Constitution Principle III concern this entry originally weighed was really about which
  *container* renders them, not whether they exist as separate components at all. Hosting them in
  `EditProfileComponent` keeps that concern satisfied (the host stays a thin accordion shell plus
  its own Section-1 form, not a component that absorbs each section's field-level logic) while
  matching what the feature's own originating request already said: "Once the patient is created the
  patient must log into their account. Go to the edit profile and complete[d] the other fields."
  (spec.md's Input quote). An accordion (not a linear `MatStepper`) still matches FR-012's "any
  order" requirement — a stepper implies a required sequence this feature explicitly does not have.
- **Alternatives considered**: A `MatStepper` wizard — rejected as implying an order the spec
  explicitly says isn't required.
- **Revision (post-implementation)**: This entry originally decided on a separate, Patient-only
  routed page (`patient-profile/`, `canMatch: [roleGuard('PATIENT')]`) with its own nav link,
  reasoning that folding five separately-timed sections into `EditProfileComponent` would strain
  Principle III's "small, independently testable components" past what it was designed for. That
  page was built, shipped, and then rejected in direct user feedback after seeing it live: "The
  complete your profile should not be a separate tab. It should be a part of edit profile." The
  concern the original decision was protecting against (an unmanageable single component) doesn't
  actually apply once the section sub-components stay separate and are merely *hosted* by
  `EditProfileComponent` rather than inlined into it — the "Decision" and "Rationale" above describe
  the corrected design; the separate page, its route, and its nav link were removed. FR-025 (a
  proactive "profile incomplete" banner on the Patient home page, and a proactively disabled
  "Schedule appointment" nav link — see the new `ProfileCompletionStatusService`, a shared signal
  written by `EditProfileComponent` and read by both `AppShellComponent` and
  `PatientHomeComponent`) was added at the same time, from the same round of feedback.

## 15. Medications/Allergies are bulk-replaced per save, not patched entry-by-entry

- **Decision**: `PATCH /api/v1/me/profile/clinical-history` accepts the Patient's **entire current**
  medications array and allergies array on every save and replaces each list wholesale
  (delete-then-reinsert in `ClinicalHistoryService`, inside one transaction).
- **Rationale**: Direct application of this project's own Backend/API Standards: "A fixed-shape
  collection that a client always edits as a whole (e.g., a weekly schedule grid) MUST be replaced
  in bulk via a single write, not patched field-by-field." A Patient's medications/allergies list is
  exactly this kind of collection — the frontend always has and edits the whole list at once.
- **Alternatives considered**: Per-entry `POST`/`PATCH`/`DELETE` endpoints for individual medication
  and allergy rows — rejected as more endpoints and more client-side state synchronization for no
  behavioral benefit, directly contrary to the standard above.

## 16. Section 3 (Insurance) moves out of the general `PATCH /me/profile`, onto its own endpoint

- **Decision**: `patientDetails` (insurance) is **removed** from `PATCH /api/v1/me/profile`'s
  request/response and gets its own `PATCH /api/v1/me/profile/insurance`. `GET /api/v1/me/profile`
  continues to return every section (including insurance) in one combined read — only the *write*
  side is split.
- **Rationale**: FR-012 treats Sections 2 through 5 as uniformly independent, separately-savable
  units. Leaving Section 3 bundled into the general Section-1 PATCH (its Feature 011 shape) while
  Sections 2/4/5 each get their own save endpoint would make Section 3 an inconsistent exception for
  no functional reason, and would reintroduce exactly the null-means-"don't touch"-vs-null-means-
  "clear it" ambiguity a single combined write endpoint creates once independent per-section saves
  are required. This is a breaking change to an already-shipped contract, but a contained one — the
  three existing fields relocate together with their four new siblings, and `EditProfileComponent`/
  `ProfileService`/`profile.service.spec.ts` are already being touched by this feature regardless
  (research.md #14, #1), so updating this one call site is not extra unplanned work.
- **Alternatives considered**: Leaving Insurance in the general `PATCH /me/profile` for backward
  compatibility, only Sections 2/4/5 getting new endpoints — rejected as leaving an arbitrary,
  hard-to-explain inconsistency in the API surface (why does Insurance save differently from
  Emergency Contact?) purely to avoid touching one call site that's already in scope.

## 17. Reusing `AddressDto`/`AddressFormComponent`, `NotificationService`, `FontAwesome`, existing color tokens

- **Decision**: No changes to any of these — reused exactly as-is, same as every prior feature.
- **Rationale**: Already shared, proven value objects/services on both sides of the stack; no new
  need this feature introduces changes that.
- **Alternatives considered**: None.
