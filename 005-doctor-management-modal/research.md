# Phase 0 Research: Doctor Management (List, Detail, and Modal Add)

## 1. Does this feature need any backend change?

**Decision**: No. Zero backend code, contract, or schema changes.

**Rationale**: `DoctorController` already exposes `GET /api/v1/clinics/{clinicId}/doctors`
returning `List<UserResponse>` (which already includes `firstName`, `lastName`, `email`,
`dateOfBirth`, `address`, and `specialty` — everything User Story 1's row-expansion detail needs)
and `POST /api/v1/clinics/{clinicId}/doctors` accepting `DoctorOnboardingRequest` (everything the
new dialog's fields step needs), both already clinic-scoped via `ClinicAccess.requireClinicAdminOf`.
The frontend's `DoctorOnboardingService` already wraps both calls. Nothing about this feature's
scope — a different UI shape for viewing and creating the same data — requires new fields, new
validation, or a new endpoint.

**Alternatives considered**: A dedicated `GET /clinics/{clinicId}/doctors/{doctorId}` single-doctor
endpoint was considered for the row-expansion detail, but rejected — the list endpoint already
returns full `UserResponse` objects, so fetching one again per row-click would be a redundant round
trip for data already in hand, the same reasoning Feature 003 used to justify reusing
`GET /clinics` for its Registered Clinics table instead of adding a per-clinic detail endpoint.

## 2. How should the doctor row's expanded detail be implemented?

**Decision**: Reuse the exact pattern `SystemAdminHomeComponent` already uses for its Registered
Clinics table: a local `expandedIds` signal holding a `Set` of expanded row IDs, a `toggle()` method,
`multiTemplateDataRows` on the `mat-table`, and a second `matRowDef` bound to an `expandedDetail`
column with `[hidden]="!isExpanded(row)"`.

**Rationale**: This pattern is already proven, tested, and in the codebase for the same visual/
interaction requirement (independently expandable/collapsible rows, in-place, no navigation) on a
near-identical screen shape (a Clinic-Admin-scoped list, formerly a System-Admin-scoped list).
Constitution Principle VI favors the straightforward, already-proven solution over inventing a
second expansion mechanism or extracting a shared abstraction before a second, sufficiently similar
use justifies one.

**Alternatives considered**: A shared `ExpandableTable`/directive abstraction was considered, but
rejected as premature — this would be only the second use of the pattern, and Feature 003 itself
didn't extract one for its own (first) use; Principle VI explicitly disfavors layers the current
feature doesn't need. A separate row-click-to-navigate detail page was also considered but rejected
because it re-introduces the "full-page navigation away from the list" friction this feature and
Feature 003's precedent both deliberately avoid.

## 3. How should the two-step (fields → confirm) pop-up be structured?

**Decision**: One `AddDoctorDialogComponent`, opened via Angular Material's `MatDialog`, holding a
single `step` signal (`'fields' | 'confirm'`) and a single reactive form instance for the whole
dialog's lifetime. The fields step renders the form (same shape as the retired full-page form:
`firstName`, `lastName`, `email`, `dateOfBirth`, `specialty`, `address` via the existing
`createAddressFormGroup`). Moving to the confirm step only changes which part of the template is
shown — the form's value is not cleared or re-created — so "confirm" is a read-only rendering of
`form.getRawValue()` and "back" simply flips `step` back to `'fields'` with the same form instance,
satisfying FR-007a's "preserve what was entered" requirement for free.

**Rationale**: A single component with one form instance is the simplest way to guarantee the
confirm screen can never show stale/different data than what was entered, and that "back" round-
trips without any explicit save/restore logic. This is simpler than two chained `MatDialog`s (which
would need to pass form state between them explicitly) and simpler than a wizard/stepper library
(the project doesn't use `MatStepper` anywhere and the flow has exactly two steps).

**Alternatives considered**: Two separate dialogs (a fields dialog that closes and hands its result
to a second confirm dialog opened in its `afterClosed()` callback) were considered but rejected —
they'd need explicit data hand-off and produce a visible dialog-close/dialog-open flicker between
steps, whereas a single dialog with an internal step signal transitions instantly. `MatStepper`
inside the dialog was considered but rejected as unnecessary weight for a fixed two-step flow with
no step reordering or skipping.

## 4. What happens if creation fails after the Clinic Admin clicks "Confirm"?

**Decision**: On failure, call `NotificationService.error(...)` with the server's message (same
pattern as every other onboarding flow, Feature 004) and set `step` back to `'fields'`, with the
form's values untouched.

**Rationale**: FR-009 requires the Clinic Admin be able to "correct and retry rather than starting
over." A failure (e.g., duplicate email) is only fixable by editing a field, so returning to the
fields step — not staying on the now-stale confirm summary — is what lets them actually act on the
error. This mirrors the existing single-step onboarding forms, which already redisplay the
(unchanged) form with an error toast on failure.

**Alternatives considered**: Staying on the confirm step and showing the error there (requiring a
second explicit "edit" action to get back to the fields) was considered but rejected as an extra,
unnecessary click versus returning directly to the fields, which is where the fix must happen
anyway.

## 5. What happens to the existing full-page add-doctor form and its route?

**Decision**: Remove `DoctorOnboardingFormComponent` (`.ts`/`.html`/`.spec.ts`) and the `doctors/new`
entry in `app.routes.ts` entirely.

**Rationale**: Today, nothing in the app links to `/doctors/new` — it's only reachable by typing the
URL directly — and this feature gives the Doctors page its own, fully-reachable add flow. Keeping
the old full-page form around after the dialog exists would leave two divergent ways to add a
doctor with no UI path to one of them, which Constitution Principle VI explicitly disfavors.
Feature 003 set the direct precedent for this exact move: it removed the old plain
`ClinicListComponent`/`/clinics` screen outright when `SystemAdminHomeComponent`'s richer table
superseded it, rather than leaving the old screen in place unused.

**Alternatives considered**: Keeping `/doctors/new` as a redirect to the Doctors page (opening the
dialog automatically) was considered but rejected as unnecessary complexity for a route with zero
existing inbound links to preserve.

## 6. What does the expanded row's detail panel show, given some fields already appear as table columns?

**Decision**: The expanded panel shows all "full detail" fields from FR-003 — email, date of birth,
specialty, and the full address — even though email and specialty are already visible as columns in
the collapsed row.

**Rationale**: `SystemAdminHomeComponent`'s own expanded panel already repeats data shown in a
collapsed column (city appears both as a table column and again inside the expanded panel's full
address line), so there is direct precedent in this codebase for a "full detail" panel to restate
already-visible fields rather than awkwardly excluding them. Consistency with that existing,
already-shipped pattern was preferred over a bespoke "detail panel shows only what's not already a
column" rule that would make the two expandable tables in the app behave differently from each
other for no user-facing benefit.

**Alternatives considered**: Showing only date of birth and address in the expanded panel (omitting
the already-visible email/specialty) was considered but rejected for the consistency reason above,
and because the spec's own Acceptance Scenario 1 (User Story 1) lists all of first/last name,
email, date of birth, address, and specialty together as "full details" without carving out an
exception for already-visible ones.
