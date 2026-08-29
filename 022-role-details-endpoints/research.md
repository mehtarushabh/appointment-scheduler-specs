# Phase 0 Research: Role Details Endpoints

Builds directly on feature 021 (`appointment-scheduler-specs/021-user-data-restructuring`), which
established the `patient_details` consolidation, the `ProfileController`/`PatientDetailsController`
split, and the find-or-create-and-mutate-only-own-fields discipline this feature reuses rather than
re-deriving.

## 1. Where `biologicalSex` moves back to, and how

**Decision**: Re-add `biologicalSex` as a plain nullable column on `users`, exactly as it existed
*before* feature 021 moved it to `patient_details` — a field with a getter/setter on `User`, never
a constructor parameter. Two-step migration (V16 backfill from `patient_details`, V17 drop the
column there), per Constitution Principle IV, mirroring feature 021's own V14/V15 precedent.

**Rationale**: Checked `User.java`'s pre-021 shape directly (this session's own earlier edit) —
`biologicalSex` was already never part of the constructor, only settable afterward via
`setBiologicalSex()`. Restoring that exact shape means the constructor signature never changes,
so none of the dozens of existing `new User(...)` call sites across services and tests need to
change — only the few call sites that now need to *set* it (Doctor onboarding, Clinic Admin
onboarding) gain one extra line each. Widening the constructor itself would ripple into every test
fixture in the backend suite for no benefit, since the field is independently nullable at
construction time regardless.

**Alternatives considered**: Adding `biologicalSex` as a 10th constructor parameter — rejected,
same reasoning as above; a much larger, unjustified diff for a field that was never
constructor-bound even in its original, pre-021 form.

## 2. Which onboarding requests gain `biologicalSex`, confirmed against the real DTOs

Read `UserOnboardingRequest.java`, `DoctorDtos.java`, `PatientOnboardingRequest.java`,
`ClinicController.java`, `ClinicAdminController.java`, `ClinicService.java`,
`ClinicAdminService.java` directly rather than assuming from the class names.

**Finding**: `UserOnboardingRequest` (firstName/lastName/email/dateOfBirth/address, all required)
is the *shared* request type for both Clinic-Admin-creation paths that exist today:

- `ClinicController.onboardClinic()` → `ClinicOnboardingRequest.firstClinicAdmin` — a System Admin
  registering a new clinic, which creates that clinic's first Clinic Admin in the same request.
- `ClinicAdminController.onboardClinicAdmin()` — an existing Clinic Admin onboarding an additional
  Clinic Admin for their own clinic.

Adding `biologicalSex` to `UserOnboardingRequest` itself therefore covers *both* Clinic-Admin
creation paths in one change. `PatientOnboardingRequest` is a genuinely separate, non-inheriting
record (its own doc comment already says so: "Replaces `UserOnboardingRequest` for this one flow
only") — confirmed by reading it directly, not by name alone — so it is completely unaffected,
satisfying FR-012. `DoctorDtos.DoctorOnboardingRequest` is also its own flat record (does not
extend `UserOnboardingRequest` on the backend, unlike the frontend's TypeScript interface, which
does) — it needs its own separate `biologicalSex` field added.

**Decision**: Add `@NotNull BiologicalSex biologicalSex` to `UserOnboardingRequest` and to
`DoctorDtos.DoctorOnboardingRequest` — two edits, covering all three account-creation flows
(Doctor, both Clinic Admin paths). `PatientOnboardingRequest` untouched.

## 3. `ProfileCompletionService`'s Basic-Information check now spans two tables

**Finding**: Post-021, `isBasicInformationComplete` reads both `biologicalSex` and `personalPhone`
from `patient_details` (both moved there by feature 021). Post-022, `biologicalSex` moves back to
`users` while `personalPhone` stays on `patient_details` (feature 021's `PatientDetailsResponse`
gains it as its own field per this feature's FR-002, it does not move again) — so this one check now
reads from two different sources for its two fields, where it previously read one field's worth
from one.

**Decision**: `isBasicInformationComplete` first confirms the `User` row has a non-null
`biologicalSex` (`userRepository`, already a dependency), then confirms the `patient_details` row
has a non-null `personalPhone` (`patientDetailsRepository`, already a dependency) — short-circuiting
false as soon as either check fails, same overall behavior as before, sourced from two tables
instead of one.

## 4. `profileComplete` on `MyProfileResponse` — the exact pre-021 formula, restored

**Finding**: Before feature 021 split `PatientDetailsResponse` out, `ProfileService.toResponse()`
computed `boolean profileComplete = !isPatient || sectionStatus.isFullyComplete();` — `true` for
every non-Patient role unconditionally, never a real completeness check for them (there's nothing
for a Doctor/Clinic Admin/System Admin to be "incomplete" about). Feature 021 removed this entirely
from `MyProfileResponse` since it moved to `PatientDetailsResponse` (Patient-only, gated behind
`requirePatient()`).

**Decision**: Restore the exact same short-circuit in `ProfileService.toResponse()`:
`profileComplete = !isPatient || profileCompletionService.isComplete(user.getId())`. This
reintroduces `ProfileCompletionService` as a `ProfileService` dependency (removed in feature 021's
narrowing, since nothing else in `ProfileService` needs it) — no circularity risk, confirmed:
`ProfileCompletionService` depends only on `UserRepository`/`PatientDetailsRepository`/
`ConsentRecordRepository`, never back on `ProfileService`.

**Alternatives considered**: Computing `profileComplete` freshly inside `PatientDetailsService`
only, and having `ProfileService` call *that* service for the value — rejected: it would make the
"operate-the-app" endpoint (`/me/profile`, fetched by every role) depend on a Patient-only service
merely to get `true` back for three roles out of four. Calling `ProfileCompletionService` directly
(the same lower-level service `PatientDetailsService` itself calls) is the smaller, more direct
dependency.

## 5. Doctor's specialty edit — matching Patient's per-section discipline exactly

**Finding**: `ProfileService.applyDoctorDetails()` (the code being removed from `ProfileService`)
already does find-or-create-and-mutate on `DoctorDetails` via `DoctorDetailsRepository` — the exact
same discipline feature 021 established for `patient_details`. Moving it into a new
`DoctorDetailsService` is a relocation of already-correct logic, not a rewrite.

**Decision**: New `DoctorDetailsService.updateDoctorDetails(userId, request)` moves
`applyDoctorDetails`'s body verbatim (find-or-create by `doctorDetailsRepository.findById(user.getId())`,
`.orElseGet(() -> new DoctorDetails(user, specialty))`, `setSpecialty`, save) — the only change is
its caller (a new `PATCH /me/doctor-details` instead of being nested inside `PATCH /me/profile`),
and that it now requires a loaded `User` (already true today — `DoctorDetails`'s constructor takes
a `User`, not a bare `UUID`, unlike `PatientDetails`).

## 6. Clinic Admin's and System Admin's empty detail endpoints — no new table

**Finding**: Feature 021's own Assumptions already rejected an empty `clinic_admin_details` table
for the same reason this feature's spec Assumptions restate: nothing exists yet to store.

**Decision**: `ClinicAdminDetailsController`/`SystemAdminDetailsController` each get a matching
`...DetailsService` that performs only a role check (via the caller's already-authenticated
principal) and returns a fixed, zero-field response record — no repository, no migration, no
table. This keeps the controller → service layering Constitution Principle II requires (no
business logic inline in the controller) without inventing persistence for data that doesn't exist.
When either role gains a real field, a real table and repository arrive with it, at that time — not
before.

## 7. Frontend: `GET /me/profile` becomes a once-per-shell-mount, cache-reused fetch

**Finding**: `AppShellComponent` already re-fetches an entire profile response on every mount
(today: `/me/patient-details`, Patient only) purely to read one boolean. `EditProfileComponent`
separately fetches `/me/profile` on its own `ngOnInit()`. Neither currently shares a cache with the
other.

**Decision**: `ProfileService` (frontend) gains an in-memory signal cache and a `loadMyProfile()`
method that returns the cached value if already fetched this page-load, or fetches and caches it
otherwise; `updateMyProfile()` updates the same cache on success. `AppShellComponent`'s completion-
sync effect calls `loadMyProfile()` for *every* authenticated role (not just Patient — every role
now needs `profileComplete`'s host response fetched once, even though only Patient's nav-gating
reads the flag), reading `profileComplete` off the lean result instead of calling
`getPatientDetails()`. `EditProfileComponent.ngOnInit()` also calls `loadMyProfile()` — since the
shell always mounts first, this resolves from the cache instantly, no second network call.

**Alternatives considered**: Persisting this cache to `sessionStorage` alongside `AuthSession`
(surviving a page refresh) — rejected as unnecessary: `AppShellComponent`'s effect already re-fires
on every shell mount (including a refresh, since `currentUser()`'s restored value triggers it once
on load), so an in-memory-only cache naturally refetches once per page-load without needing
persistence, and `/me/profile`'s new lean shape makes that refetch cheap. Chaining the fetch inside
`AuthService.login()` (a three-way chain: login → me → profile) — rejected: it wouldn't cover the
page-refresh case (login isn't re-called on refresh, only `restoreSession()` is), so the shell's
existing mount-time effect is the one mechanism that already covers both a fresh login and a
refreshed page.

## 8. Doctor's Edit Profile page: a second saved panel, not a section-list

**Finding**: Patient's section-list UI (nav + one detail area, feature 017) exists because Patient
has five sections — unwieldy to show at once. A Doctor gains exactly one new independently-saved
section (Specialty) alongside the existing Basic Information form — two sections total.

**Decision**: A Doctor's Edit Profile page shows the existing Basic Information form, with a new,
separate Specialty panel below it (its own card, its own Save action, same self-contained-component
pattern as `InsuranceSectionComponent` et al.) — no section-list navigation. Building the full
section-list machinery for a two-item case is disproportionate (Constitution Principle VI); the
existing Patient section-list precedent is reused only where the reason for it (many sections)
actually applies.

**Alternatives considered**: Reusing `EditProfileComponent`'s section-list/`selectedSection`
machinery for Doctor too — rejected as premature generalization for a role that has, and is
expected to keep having, exactly one extra field.
