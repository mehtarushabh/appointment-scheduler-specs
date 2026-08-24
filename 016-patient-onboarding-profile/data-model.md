# Phase 1 Data Model: Patient Onboarding & Profile Completion

Builds directly on Feature 001's `users`/`clinic_patient_associations` and Feature 011's
`patient_details` (research.md #1, #2). New enums use the established `@Enumerated(EnumType.STRING)`
convention (research.md, backend investigation) — no lookup tables, no DB `CHECK` constraints.
Every new/altered column is nullable (booleans default `FALSE`) — no DB-level `NOT NULL` enforces a
section's "required" fields; completeness is a service-layer computation only (research.md #5, #6),
consistent with Feature 011's precedent that role-conditional requiredness stays in the service
layer, not in schema constraints or DTO annotations.

## Entity: `users` (existing table, Feature 001) — two columns added

| Field | Column | Type | Nullable | Notes |
|---|---|---|---|---|
| `biologicalSex` | `biological_sex` | `BiologicalSex` enum (STRING) | Yes | Patient-only in practice (FR-007); null for every other role and for a Patient who hasn't supplied it yet. Not set by Clinic Admin at onboarding (FR-005). |
| `personalPhone` | `personal_phone` | `VARCHAR(30)` | Yes | Same as above. |

New enum, `BiologicalSex`: `MALE`, `FEMALE`, `INTERSEX`, `PREFER_NOT_TO_SAY` (spec Assumptions).
Reused verbatim for `patient_details.policyholder_biological_sex` below.

**Migration (V9)**: `ALTER TABLE users ADD COLUMN biological_sex VARCHAR(30), ADD COLUMN
personal_phone VARCHAR(30);` — additive only, no backfill.

## Entity: `PatientDetails` (existing table `patient_details`, Feature 011) — five columns added

| Field | Column | Type | Nullable | Notes |
|---|---|---|---|---|
| `insuranceName` | `insurance_name` | `VARCHAR(255)` | Yes | **Existing** (Feature 011) — now "Insurance Payer Name" (FR-014), same column, no rename. |
| `groupId` | `group_id` | `VARCHAR(255)` | Yes | **Existing** — now "Group Number." |
| `memberId` | `member_id` | `VARCHAR(255)` | Yes | **Existing** — now "Policy/Member ID." |
| `hasNoGroupNumber` | `has_no_group_number` | `BOOLEAN NOT NULL DEFAULT FALSE` | No (has a default) | New. Set `true` when the Patient explicitly indicates their plan has no group number (FR-014, research.md #6); Section 3's Group Number requirement is satisfied by `group_id IS NOT NULL OR has_no_group_number`. |
| `policyholderName` | `policyholder_name` | `VARCHAR(255)` | Yes | New, required for Section 3 completeness (FR-014). |
| `policyholderRelationship` | `policyholder_relationship` | `PolicyholderRelationship` enum (STRING) | Yes | New. `SELF`, `SPOUSE`, `CHILD` (FR-014). |
| `policyholderDateOfBirth` | `policyholder_date_of_birth` | `DATE` | Yes | New. Pre-filled from the Patient's own `dateOfBirth` when relationship is `SELF` — a one-time copy at save time, not a live link (spec Assumptions). |
| `policyholderBiologicalSex` | `policyholder_biological_sex` | `BiologicalSex` enum (STRING) | Yes | New. Same pre-fill-on-`SELF` behavior. |

**Migration (V10)**: `ALTER TABLE patient_details ADD COLUMN has_no_group_number BOOLEAN NOT NULL
DEFAULT FALSE, ADD COLUMN policyholder_name VARCHAR(255), ADD COLUMN policyholder_relationship
VARCHAR(30), ADD COLUMN policyholder_date_of_birth DATE, ADD COLUMN policyholder_biological_sex
VARCHAR(30);` — additive only, no backfill (Feature 011's three existing columns are untouched).

## Entity: `EmergencyContact` (new table `emergency_contacts`)

One row per Patient, at most — may not exist until the Patient's first save of Section 2 (FR-013).

| Column | Type | Nullable | Notes |
|---|---|---|---|
| `user_id` | `UUID` | No (PK, FK → `users.id`) | |
| `contact_full_name` | `VARCHAR(255)` | Yes | Required for Section 2 completeness. |
| `relationship` | `VARCHAR(30)` (`EmergencyContactRelationship` enum) | Yes | Required. `SPOUSAL`, `PARENT`, `SIBLING`, `FRIEND`, `GUARDIAN`, `OTHER` (spec Assumptions). |
| `primary_phone` | `VARCHAR(30)` | Yes | Required. |
| `secondary_phone` | `VARCHAR(30)` | Yes | Optional (FR-013) — never counted toward completeness. |

**Migration (V11)**: `CREATE TABLE emergency_contacts (user_id UUID PRIMARY KEY REFERENCES
users(id), contact_full_name VARCHAR(255), relationship VARCHAR(30), primary_phone VARCHAR(30),
secondary_phone VARCHAR(30));`

## Entities: Section 4 — `ClinicalHistorySummary`, `Medication`, `Allergy` (new tables)

### `ClinicalHistorySummary` (table `clinical_history_summaries`)

One row per Patient, at most.

| Column | Type | Nullable | Notes |
|---|---|---|---|
| `user_id` | `UUID` | No (PK, FK → `users.id`) | |
| `personal_medical_history` | `TEXT` | Yes | Free-text narrative (spec Assumptions). Required (non-blank) for Section 4 completeness — a non-blank value (even "None") is itself the confirmation signal (research.md #6). |
| `family_medical_history` | `TEXT` | Yes | Same treatment as above. |
| `preferred_pharmacy_name` | `VARCHAR(255)` | Yes | Free-text (spec Assumptions); required non-blank. |
| `medications_reviewed` | `BOOLEAN NOT NULL DEFAULT FALSE` | No | Set `true` the first time the Patient saves the medications list, whether it ends up empty or populated (research.md #6). |
| `allergies_reviewed` | `BOOLEAN NOT NULL DEFAULT FALSE` | No | Same, for the allergies list. |

### `Medication` (table `medications`) — zero or more per Patient

| Column | Type | Nullable | Notes |
|---|---|---|---|
| `id` | `UUID` | No (PK, generated) | |
| `user_id` | `UUID` | No (FK → `users.id`, indexed) | |
| `name` | `VARCHAR(255)` | No | A saved entry always has all three fields (FR-015); the list itself may be empty. |
| `dosage` | `VARCHAR(255)` | No | |
| `frequency` | `VARCHAR(255)` | No | |

### `Allergy` (table `allergies`) — zero or more per Patient

| Column | Type | Nullable | Notes |
|---|---|---|---|
| `id` | `UUID` | No (PK, generated) | |
| `user_id` | `UUID` | No (FK → `users.id`, indexed) | |
| `category` | `VARCHAR(30)` (`AllergyCategory` enum) | No | `MEDICATION`, `FOOD`, `ENVIRONMENTAL`, `LATEX` (FR-015). |
| `description` | `VARCHAR(255)` | No | |
| `severity` | `VARCHAR(30)` (`AllergySeverity` enum) | No | `MILD`, `MODERATE`, `SEVERE_ANAPHYLAXIS` (FR-015). |

**Migration (V12)**: creates all three tables together (research.md #4) — `clinical_history_summaries`
(`user_id` PK/FK), `medications` (`id` PK, `user_id` FK, indexed), `allergies` (`id` PK, `user_id`
FK, indexed).

**Lifecycle (medications/allergies)**: Bulk-replaced on every save of Section 4's clinical-history
endpoint (research.md #15) — the full current list is sent and the stored rows are replaced
wholesale in one transaction, never patched entry-by-entry.

## Entity: `ConsentRecord` (new table `consent_records`)

Immutable, append-only — one row per Patient per accepted document version. **Never** updated or
deleted once created (FR-017); enforced by omission (no update/delete method exists on
`ConsentRecordRepository` beyond `save`/`findBy...`), consistent with Constitution Principle VI's
proportionate-security guidance — no special DB-level tamper-proofing beyond ordinary
authenticated, authorized access.

| Column | Type | Nullable | Notes |
|---|---|---|---|
| `id` | `UUID` | No (PK, generated) | |
| `user_id` | `UUID` | No (FK → `users.id`, indexed) | |
| `document_type` | `VARCHAR(30)` (`ConsentDocumentType` enum) | No | `CONSENT_TO_TREAT`, `NPP` (FR-016). |
| `document_version` | `VARCHAR(30)` | No | e.g. `"v1"`. Server-determined at acceptance time from the code-level current-version constant (research.md #7) — never client-supplied. |
| `accepted_at` | `TIMESTAMP WITH TIME ZONE` | No | Server clock, UTC (FR-017). |
| `ip_address` | `VARCHAR(64)` | No | Captured server-side from the request (research.md #9) — never client-supplied. |
| `user_agent` | `VARCHAR(512)` | No | Same. |
| `signature_text` | `VARCHAR(255)` | No | The Patient's typed full name (research.md #8) — not a drawn/Base64 image. |

**Migration (V13)**: `CREATE TABLE consent_records (id UUID PRIMARY KEY, user_id UUID NOT NULL
REFERENCES users(id), document_type VARCHAR(30) NOT NULL, document_version VARCHAR(30) NOT NULL,
accepted_at TIMESTAMPTZ NOT NULL, ip_address VARCHAR(64) NOT NULL, user_agent VARCHAR(512) NOT
NULL, signature_text VARCHAR(255) NOT NULL);` plus an index on `user_id`.

**Required documents** (code-level constant, not a table — research.md #7): `CONSENT_TO_TREAT`
("Consent to Treat", current version `"v1"`), `NPP` ("Notice of Privacy Practices (NPP)", current
version `"v1"`). The enum holds only this metadata — body text lives outside it entirely, in
versioned Markdown files under `src/main/resources/consent-documents/` (`consent-to-treat-v1.md`,
`npp-v1.md`), each currently holding placeholder text (FR-018), read via Spring's classpath
resource loading rather than embedded as a Java string. A version's file is never deleted or
overwritten — a future version bump adds a new file (`npp-v2.md`) alongside the old one, so a
patient's historical acceptance of an older version can still be shown against what it actually
said (research.md #7).

## Derived concept: Profile Completion Status

Not a stored column anywhere (research.md #5) — `ProfileCompletionService.isComplete(patientId)`
computes, on every call:

```text
biologicalSex != null
  AND personalPhone != null
  AND emergencyContact exists AND contactFullName/relationship/primaryPhone all non-null
  AND patientDetails exists AND insuranceName/memberId/policyholderName/policyholderRelationship/
      policyholderDateOfBirth/policyholderBiologicalSex all non-null
      AND (groupId != null OR hasNoGroupNumber)
  AND clinicalHistorySummary exists AND personalMedicalHistory/familyMedicalHistory/
      preferredPharmacyName all non-blank AND medicationsReviewed AND allergiesReviewed
  AND for every currently-required document (research.md #7), a ConsentRecord exists for that
      Patient with documentType matching and documentVersion == that document's current version
```

Recomputed fresh every time it's checked — by `ProfileService` (for the Patient's own profile read)
and by `AppointmentService.book()` (the scheduling gate, FR-020). This is what makes FR-021 (a
previously-complete Patient becomes incomplete again when a requirement changes) automatic: the
next computation simply evaluates against whatever is current, with no explicit re-flagging step.

## Entity relationship summary

```text
users (1) ──── (0..1) patient_details            [Section 3 — Feature 011, extended]
users (1) ──── (0..1) emergency_contacts          [Section 2]
users (1) ──── (0..1) clinical_history_summaries  [Section 4 narrative/pharmacy + review flags]
users (1) ──── (0..*) medications                 [Section 4 list]
users (1) ──── (0..*) allergies                   [Section 4 list]
users (1) ──── (0..*) consent_records             [Section 5, immutable/append-only]
```

All six relationships are keyed off `users.id`; only `patient_details` (Feature 011) has any prior
consumer. None are wired as JPA relationships on `User.java` itself — each is queried directly by
the service that owns it (`ProfileService`/`ProfileCompletionService`), matching Feature 011
research.md #4's precedent for Patient-only extensions with no pre-existing compatibility need.

## Validation Rules Summary

- All "required for completeness" rules above are enforced in `ProfileCompletionService` and, for
  each individual write, in the owning service (`ProfileService`/`ClinicalHistoryService`/
  `ConsentService`) — never as DB `NOT NULL` constraints or Bean Validation annotations on
  fields that must support partial/incremental save (FR-012).
- `PatientOnboardingRequest` (clinic-admin-facing): `email` is the only annotation-enforced
  required field; `firstName`/`lastName`/`dateOfBirth`/`address` are validated together, in
  `PatientService`, only when no existing Patient matches the email (research.md #11).
- `medications`/`allergies` entries: `name`/`dosage`/`frequency` and
  `category`/`description`/`severity` respectively are always required *within* a saved entry — an
  incomplete entry is never persisted; the list itself may be empty.
- `consent_records`: every column is required at the database level — this table has no partial-save
  concept; a row is only ever written once a full, valid acceptance has occurred.

## State Transitions

- **Profile Completion Status**: `Incomplete → Complete` when every check in the derived-concept
  section above passes; `Complete → Incomplete` when it stops passing — either because the Patient
  changed something (not expected in practice, since sections only add data) or, per FR-021, because
  the *requirements* changed (a new field, a new document, or a document version bump). No explicit
  transition code exists for the second case — it falls out of "always computed fresh" (research.md
  #5).
- **ConsentRecord**: `(none) → Accepted`, permanent. No further transitions — a new version being
  required does not alter or remove the old acceptance record; it simply means a new `ConsentRecord`
  row (new `documentVersion`) is needed for the Patient to be considered current again.
