# Phase 0 Research: Edit Profile Page Redesign

All items below were decided from the spec, the project constitution, and direct inspection of the
existing backend/frontend codebases (in particular Feature 011's Edit Profile foundation and
Feature 016's five-section profile model) — none require external NEEDS CLARIFICATION follow-up.

## 1. Per-section completeness is exposed by decomposing `ProfileCompletionService`, not duplicating its rules

- **Decision**: `ProfileCompletionService` already computes each section's completeness internally
  via five private checks (`user.getBiologicalSex()`/`getPersonalPhone()` inline at the top of
  `isComplete()`, plus the existing `isEmergencyContactComplete`, `isInsuranceComplete`,
  `isClinicalHistoryComplete`, `areAllCurrentConsentsAccepted`). This feature (a) extracts the
  inline Biological Sex/Personal Phone check into its own named method,
  `isBasicInformationComplete(UUID patientId)`, alongside the other four; (b) adds one new public
  method, `sectionCompletionStatus(UUID patientId)`, returning a new record —
  `ProfileDtos.SectionCompletionStatus(boolean basicInformation, boolean emergencyContact, boolean
  insurance, boolean clinicalHistory, boolean consents)` with an `isFullyComplete()` method — built
  from those same five private checks; and (c) rewrites the existing public `isComplete(UUID)` as a
  one-line call to `sectionCompletionStatus(patientId).isFullyComplete()`. `AppointmentService.book()`
  and every other existing caller of `isComplete(UUID)` are unaffected — its signature and behavior
  are unchanged.
- **Rationale**: spec.md FR-005 and FR-012 are explicit that this feature MUST reuse each section's
  already-established completeness rule, not redefine it. The five per-section checks already exist
  as the actual source of truth; the only gap is that they're private and only ever combined into
  one aggregate boolean. Exposing them as a small, named result type is the direct, minimal way to
  satisfy FR-005 with zero risk of the two rules (aggregate vs. per-section) drifting apart, since
  they become literally the same five method calls.
- **Alternatives considered**: Re-deriving "is this section complete" on the frontend from the field
  values already present in `MyProfileResponse` (e.g., checking `insurance.insuranceName != null &&
  ...` in TypeScript) — rejected as duplicating business rules in a second location with no
  mechanism to keep it in sync if a future feature changes what a section requires (e.g., a new
  required Insurance field), which is exactly the kind of two-sources-of-truth risk this project's
  "derive fresh on read" Backend/API Standard exists to prevent. A new, separate
  `SectionCompletionService` — rejected as an unneeded second service for logic that already lives
  in, and is already scoped correctly to, `ProfileCompletionService`.

## 2. `MyProfileResponse` gains one new, additive, Patient-only field: `sectionStatus`

- **Decision**: `ProfileDtos.MyProfileResponse` gains one new field, `SectionCompletionStatus
  sectionStatus`, populated in `ProfileService.toResponse()` the same way `insurance`/
  `emergencyContact`/`clinicalHistory` already are: `profileCompletionService.sectionCompletionStatus(user.getId())`
  for a Patient caller, `null` for every other role. The existing `profileComplete` field is kept
  (still `boolean`, still present for every role) but is now computed as
  `!isPatient || sectionStatus.isFullyComplete()` — the same value as before, just derived from the
  one already-fetched `sectionStatus` instead of a second, separate call into
  `ProfileCompletionService`. No other field on `MyProfileResponse` changes shape.
- **Rationale**: This is a purely additive contract change — every existing consumer of
  `MyProfileResponse` (including every backend test asserting `profileComplete`) is unaffected. It
  follows the exact pattern Feature 016 already established for role-scoped sub-objects (`null` for
  a role the section doesn't apply to), so there's no new convention to introduce. `PatientProfileView`
  (the clinic-staff read-only view, Feature 016 FR-024) is deliberately left unchanged — spec.md's
  FR-012 scopes this feature to the Patient's own Edit Profile page only; clinic staff have no
  section-list UI to drive with this data.
- **Alternatives considered**: Returning `sectionStatus` from a new, separate endpoint the frontend
  calls alongside `GET /me/profile` — rejected as an unjustified second round trip for data that's
  cheap to compute (five lookups already keyed on an indexed `user_id`, per the same performance
  reasoning Feature 016's plan.md already established) and is naturally part of the same "the
  caller's own full profile" read this endpoint already exists to serve.

## 3. Frontend: one section shown at a time via a small selection signal, not a new routed sub-page or wizard

- **Decision**: `EditProfileComponent` gains a `selectedSection` signal (one of five section ids,
  defaulting to `'basicInformation'`) and a small computed array describing each section's id, label,
  and complete flag (from `profile().sectionStatus`), used to render the section list. The detail
  area is an `@switch` on `selectedSection()` that shows either the existing Section 1 form (for
  `'basicInformation'`) or one of the four existing section components (`InsuranceSectionComponent`,
  `EmergencyContactSectionComponent`, `ClinicalHistorySectionComponent`, `ConsentsSectionComponent`
  — all reused unchanged from Feature 016, just rendered one at a time instead of all inside an
  always-expanded `MatExpansionPanel` accordion). `MatExpansionModule` is removed from this
  component's imports, since the accordion pattern it enabled is what's being replaced.
- **Rationale**: spec.md FR-003/FR-007 require exactly this — one section's fields visible at a
  time, with each section's own save action unchanged. A signal-driven `@switch` is the smallest
  change that satisfies this: it reuses every existing section component's `[input] (output)`
  contract as-is (no changes to `InsuranceSectionComponent` etc. or their specs), and keeps the
  change contained to `EditProfileComponent`'s own template/selection logic. This is only introduced
  where a role actually has more than one section — Patient, per spec.md's own Assumptions — so
  `isPatient()` continues to gate the whole two-pane layout exactly as it already gates the Sections
  2-5 accordion today.
- **Alternatives considered**: A `MatStepper` wizard — rejected again here for the same reason
  Feature 016's research.md #14 rejected it: it implies a required sequence FR-... none of these
  sections have. A dedicated new routed sub-page per section (e.g., `/edit-profile/insurance`) —
  rejected as unnecessary routing complexity for what's fundamentally client-side view state within
  one page, and inconsistent with spec.md's explicit framing of this as "one page," not several.

## 4. "Basic Information" stays inline in `EditProfileComponent`, not extracted into its own section component

- **Decision**: Unlike Sections 2-5, Basic Information's form (first name, last name, email, date of
  birth, address, and each role's own additional fields) stays built directly into
  `EditProfileComponent`, as it already is today — it is not extracted into a fifth
  `BasicInformationSectionComponent` alongside the other four.
- **Rationale**: The other four sections were designed from the start (Feature 016) as independent,
  reusable `[input] (output)` components with no dependency on `EditProfileComponent`'s own internals.
  Basic Information's logic is different in kind: it already lives in, and is tightly coupled to,
  `EditProfileComponent` itself (it calls `this.auth.updateDisplayName(...)` directly on save, and
  drives the page's own `email`/role-conditional-validator setup) — for every role, not just Patient.
  Extracting it now would be a materially larger, riskier refactor for no consumer that needs it
  reused elsewhere, which is exactly the premature-abstraction Constitution Principle VI warns
  against ("extract only once ... duplication has become genuinely costly to maintain"). It remains
  one of the five entries in the Patient's section list (FR-002) and is presented directly (no list)
  for every other role (FR-010) either way — this decision only concerns where its code lives, not
  its place in the UI.
- **Alternatives considered**: Extracting it to match the other four's shape for symmetry — rejected
  as a cosmetic-consistency argument that doesn't outweigh the real migration risk (moving
  `auth.updateDisplayName`, the Doctor specialty validator, and the read-only email field out of
  `EditProfileComponent`) for a component with exactly one consumer.

## 5. Section-list visuals: reuse the existing success token and icon library; no new Material list module

- **Decision**: The completion checkmark reuses this app's existing `--app-sys-success` CSS custom
  property (already defined in `styles.scss` for Feature 004's success toasts) and FontAwesome's
  `faCircleCheck` icon (`@fortawesome/free-solid-svg-icons`, already imported and used for the
  Confirm action on the booking page, `book-appointment.component.ts`), rendered via the existing
  `FaIconComponent` (`@fortawesome/angular-fontawesome`). The selected section's highlighted state
  reuses the same `color="accent"` (which resolves to `--mat-sys-primary`) treatment already
  established for the shell's active nav link (`app-shell.component.scss`'s `.app-nav-link-active`).
  The section list itself is a plain templated loop of clickable elements (matching the pattern
  `app-shell.component.html`'s own nav-link loop already uses), not Angular Material's
  `MatListModule`/`mat-nav-list` — a repo-wide check found `MatListModule` used in exactly one place
  today (`my-clinics.component`, a plain non-interactive display list), not as a selectable
  navigation list, so there's no existing "selectable list" precedent it would actually be extending.
- **Rationale**: Constitution Principle III requires reusing an existing semantic color token before
  introducing a new one, and standardizing on this app's one existing icon library
  (`FontAwesome`) — `--app-sys-success` and `faCircleCheck` are both already-established, already-
  reviewed choices for "this thing succeeded/is done," so reusing them here is the direct
  application of that rule, not a new decision. Building the list as a plain loop (not a Material
  list variant) avoids forcing a fit into a component designed for a different interaction shape
  (checkbox selection lists, or read-only display lists) and matches how this app already builds its
  one other "list of clickable items with an active-state indicator" (the shell's own nav).
- **Alternatives considered**: A new custom "success" color distinct from the toast one — rejected
  outright by Principle III. `mat-selection-list` (checkbox-driven) or `mat-nav-list` (designed for
  `routerLink` navigation between actual routes, not in-page view state) — rejected as impedance
  mismatches for "exactly one item selected, plus an independent completion badge per item" that a
  plain loop expresses more directly.

## 6. No new responsive breakpoint is introduced for this feature

- **Decision**: The two-pane (section list + detail) layout does not add a deliberate responsive
  breakpoint (e.g., stacking the list above the detail area below some width). It's built with the
  same flexible, non-breakpoint-driven CSS this app's other pages already use.
- **Rationale**: A repo-wide check found zero `@media` queries anywhere in `styles.scss` or any
  component stylesheet — no screen in this application has deliberate responsive/mobile-specific
  handling today. Introducing the first one as an incidental part of this feature would be scope
  beyond what spec.md asks for and inconsistent with every other screen's current treatment; this
  application's Testing Standards explicitly treat "manual, repeatable browser-based verification"
  as the accepted approach for layout-at-breakpoints concerns when they do arise, not a requirement
  that every new layout add explicit breakpoint handling.
- **Alternatives considered**: Adding a stacked-layout breakpoint specifically for this page —
  rejected as introducing a one-off responsive pattern with no precedent elsewhere in the app, out
  of proportion with what this feature's spec actually asks for (FR-011's "follow this application's
  own existing design language").

## 7. Test impact: existing specs are updated in place, not replaced wholesale

- **Decision**: `edit-profile.component.spec.ts` is extended/updated for the new selection-based
  template (new tests for `selectedSection` defaulting and switching, section-list checkmarks
  reflecting `sectionStatus`, and no section list rendered for non-Patient roles); its existing
  Section 1 field/validation/save tests keep asserting the same behavior, with selectors updated
  where markup changed. `insurance-section.component.spec.ts`,
  `emergency-contact-section.component.spec.ts`, `clinical-history-section.component.spec.ts`, and
  `consents-section.component.spec.ts` are unchanged — those components' own `[input]`/`(output)`
  contracts don't change. Backend: `ProfileCompletionServiceTest.java` gains cases for the new
  `sectionCompletionStatus()` method (each section's flag independently true/false) alongside its
  existing `isComplete()` cases; `ProfileControllerIT.java` gains an assertion that `GET /me/profile`
  returns the correct `sectionStatus` for a Patient and `null` for other roles.
- **Rationale**: This project's Testing Standards are explicit that updating an existing test's
  selectors for a restyle is expected and is not a coverage reduction, provided the same underlying
  behavior is still asserted — exactly the situation here, since the section components' actual
  save/validation behavior is unchanged; only how many of them are visible at once, and how
  completeness is surfaced, has changed.
- **Alternatives considered**: None — this follows directly from the constitution's own stated
  standard for restyle-driven test changes.
