# Phase 1 Data Model: Select All in Multi-Select Dropdowns

**Not applicable.** This feature introduces no entity, no persisted field, and no API schema —
there is nothing to model. It adds two small pieces of derived, in-memory UI state to
`MultiSelectFilterComponent`, computed from data the component already holds:

- `allVisibleSelected()` — whether every option `filteredOptions()` currently shows is already in
  `selectedIds()` (research.md #4).
- `someVisibleSelected()` — whether at least one, but not all, of those options is selected
  (research.md #4).

Neither is new state in the sense of a new signal to keep in sync — both are derived on read from
the two signals (`searchText`, `selectedIds`) this component already owns, the same way
`filteredOptions()` itself already is.
