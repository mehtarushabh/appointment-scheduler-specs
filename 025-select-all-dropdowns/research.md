# Phase 0 Research: Select All in Multi-Select Dropdowns

## 1. Which dropdowns this actually touches

**Finding**: Searched the frontend for every `mat-select`/`MatSelectModule` usage and for every
`[multiple]`/`multiple` attribute on one. Exactly one component uses `mat-select multiple`:
`scheduling/appointments/multi-select-filter/multi-select-filter.component.ts`
(`MultiSelectFilterComponent`) — and it has exactly two consumers, both in
`appointments-list.component.html`: the Appointments page's Doctor filter and Patient filter.
Every other `mat-select` in the application (Biological Sex, State/Country in the address form,
relationship types, policyholder relationship, etc.) is single-select — `multiple` is never set.

**Decision**: Implement "select all" once, inside `MultiSelectFilterComponent` itself. This
satisfies spec.md's FR-005 ("today, and any other dropdown... added later") exactly as written:
today's two consumers get it for free, and any future dropdown that needs multi-select behavior
would naturally reach for this same existing shared component rather than hand-rolling a new
`mat-select multiple`, inheriting "select all" the same way it would inherit the search box.

**Alternatives considered**: A generic, configurable "selectable list" abstraction usable by
single- and multi-select alike — rejected as solving a problem that doesn't exist yet
(Constitution Principle VI); every actual single-select dropdown in the app has exactly one
correct value, not a "select all" concept to generalize toward.

## 2. A plain checkbox inside the panel, not a sentinel `mat-option`

**Finding**: `MultiSelectFilterComponent`'s panel already contains one non-`mat-option` control —
the search `<input>`, wrapped in a `<div>` with `(click)="$event.stopPropagation()"` and
`(keydown)="$event.stopPropagation()"` so interacting with it doesn't toggle a `mat-option` or
close the panel. This is the established, working pattern for "a real interactive control living
inside `mat-select`'s panel that isn't itself one of the selectable options."

**Decision**: Render "select all" as a `<mat-checkbox>` in the same kind of
propagation-stopped wrapper, placed directly below the search box and above the `@for` loop of
real options. Its `(change)` handler calls a new `toggleSelectAll()` method that computes the next
`selectedIds()` array directly and routes it through the existing `onSelectionChange()` — the same
method the native Material selection path already calls — so `selectionChange` continues to be
emitted from exactly one place regardless of which UI path produced the new selection.

**Alternatives considered**: A sentinel `mat-option` (e.g. `value="__all__"`) at the top of the
list — this is a common Material pattern elsewhere, but it would require filtering that sentinel
back out of every `selectionChange` emission (since a real `mat-option`'s value becomes part of
`mat-select`'s own reported selection array) and would report as "selected" through Material's
native mechanism even while search-filtering is hiding some real options — a mismatch with
FR-003. Rejected in favor of consistency with this component's own existing search-box pattern,
which sidesteps both problems entirely.

## 3. Select-all scope: the visible (search-filtered) set only, additive to hidden selections

**Finding**: `filteredOptions()` already exists and is exactly "what the panel is currently
showing, given the current search text." Nothing about the existing `selectedIds` signal
distinguishes a selection made while a search was active from one made without a search — a
selected id is just a selected id, whether or not it currently matches the search box.

**Decision**: `toggleSelectAll()` reads `filteredOptions()` for the candidate id list.
- If every one of those ids is already in `selectedIds()` (all visible selected): remove exactly
  those ids from `selectedIds()`, leaving any selected id *not* in the current filtered set
  untouched.
- Otherwise (none or only some visible selected): add every filtered id to `selectedIds()` (a set
  union), again leaving any already-selected-but-currently-hidden id untouched.

This directly implements spec.md FR-003 and Acceptance Scenario 4 — a selection never
silently disappears just because an unrelated search term is temporarily hiding it.

**Alternatives considered**: Replacing the whole selection with exactly the filtered set on every
"select all" click — rejected: this would silently discard any selection outside the current
search term, which spec.md's Assumptions explicitly call out as the more surprising, more
destructive of the two reasonable behaviors.

## 4. Indeterminate display state

**Decision**: A new `allVisibleSelected(): boolean` (true only when `filteredOptions()` is
non-empty and every filtered id is selected) drives the checkbox's `[checked]`; a new
`someVisibleSelected(): boolean` (true when at least one, but not all, filtered ids are selected)
drives `[indeterminate]`. Both read `filteredOptions()`/`selectedIds()` the same way the template
already does elsewhere in this component — no new state, just two small derived checks. When
`filteredOptions()` is empty (a search term matches nothing), both are false and the checkbox
shows its plain unchecked state — clicking it is then a no-op (there's nothing to select), which
needs no special-casing since `toggleSelectAll()` operating on an empty candidate list already
naturally changes nothing.

## 5. Backward compatibility with existing consumers

**Finding**: `appointments-list.component.ts`/`.html` only ever bind
`[options]`/`[label]`/`(selectionChange)` on `<app-multi-select-filter>` and never construct
`MultiSelectFilterComponent` internals directly.

**Decision**: No change needed in `appointments-list.component.*` — the component's public
input/output contract is unchanged by this feature, confirmed by reading its actual usage rather
than assumed.
