---

description: "Task list for highlighting the relationships of a selected column"
---

# Tasks: Highlight the relationships of a selected column

**Input**: Design documents from `specs/004-highlight-column-relations/`

**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/ui-contract.md, quickstart.md

**Tests**: Not an acceptance criterion (constitution; copilot-instructions). No test tasks were requested; validation is manual via `quickstart.md`. Do NOT run the app from the repo clone; use `../dbs_schema_lazyforges`. Tests only if the maintainer asks (agent `test-manager-executer`).

**Organization**: Grouped by user story from `spec.md` (US1-US3). Allowed edits: `lib/src/components/editor/components/table/table_component.dart`, `lib/src/components/editor/editor_component.dart`, and `README.md`. Do not touch `pubspec.yaml`, `CHANGELOG.md`, `graph_layout.dart`, `graph_routing.dart`, the in-app Help panel, or add barrels. Code comments in English; user-facing strings in Portuguese. Use nocterm 0.8.0 APIs confirmed in `~/.pub-cache/hosted/pub.dev/nocterm-0.8.0/lib/` (`GestureDetector.onTapDown`, `TapDownDetails.localPosition`, `TextStyle.fontWeight`).

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Parallelizable (different files, no dependency on an incomplete task)
- **[Story]**: US1 highlight by FK click, US2 highlight by PK click, US3 clear and stay stable

## Path Conventions

- Graph: `lib/src/components/editor/components/table/table_component.dart`
- Editor: `lib/src/components/editor/editor_component.dart`
- Docs: `README.md`

Graph and editor tasks touch shared files, so they are sequential; only the README task is parallel.

---

## Phase 1: Setup

- [X] T001 Run `dart pub get` and `dart analyze` at repo root; record baseline warnings so new ones can be distinguished (skill: `dart-run-static-analysis`)

---

## Phase 2: Foundational (Blocking Prerequisites)

- [X] T002 In `table_component.dart`, add optional params `selectedColumn` (`({String table, String column})?`, lowercase keys) and `onColumnTap` (`void Function(String table, String column)?`) to `TableGraphLayoutComponent`; with both null the output MUST stay identical to 1.0.4 (FR-004, contracts/ui-contract.md)
- [X] T003 In `table_component.dart`, build a column hit map while drawing tables: for each column row `node.y + 3 + index` record the interior span `node.x + 1 .. node.x + width - 2` (plus `offsetX`/`offsetY`) with table and column; mark a column eligible only if it is an FK or a PK that is the target of an edge in `layout.edges` (research D2)
- [X] T004 In `table_component.dart`, wrap each canvas line in `GestureDetector(onTapDown: ...)`; map the click to canvas x = `localPosition.dx.floor() + skip` and y = row index, look it up in the hit map and call `onColumnTap` only for eligible columns; ignore every other click (research D1, FR-007, FR-008). Do not add a `MouseRegion` and do not nest a horizontal scroll view (FR-012)
- [X] T005 In `editor_component.dart`, add `({String table, String column})? _selectedColumn` to the editor state and a handler that sets it, or clears it when the same column is tapped again; pass `selectedColumn` and `onColumnTap` to `TableGraphLayoutComponent` in `build`; keep the selection in memory only, never written to the project file (FR-013, data-model.md)

**Checkpoint**: clicks reach the editor state; nothing is drawn differently yet.

---

## Phase 3: User Story 1 - Highlight a relationship by clicking its FK column (Priority: P1) MVP

**Goal**: Clicking an FK row draws only its relationship heavy, bold, in front, in its own color.

**Independent Test**: Click an FK row; only that line turns double-lined and bold; all other lines look identical to before.

- [X] T006 [US1] In `table_component.dart`, derive the highlighted edges from `layout.edges` for the selection (source table/column equals the selection, case-insensitive) and keep a bold boolean matrix the same size as the canvas (research D3)
- [X] T007 [US1] In `table_component.dart`, after the normal edge pass, draw the highlighted `routedEdges` directly into the canvas, bypassing `drawAt`: `═` horizontal, `║` vertical, `╬` where highlighted lines of different orientation meet, corners `╔ ╗ ╚ ╝` from the directions of the two segments at each joint, arrowhead keeps `^ v < >`; use `edgeColorByIndex`; skip any cell inside a table rectangle (research D4, FR-003, FR-011)
- [X] T008 [US1] In `table_component.dart`, update `_buildCanvasLine` to split runs by (color, bold) and render bold runs with `TextStyle(color: color, fontWeight: FontWeight.bold)`; keep non-bold output unchanged (research D5)

**Checkpoint**: FK click highlights one relationship.

---

## Phase 4: User Story 2 - Highlight all relationships of a PK (Priority: P1)

**Goal**: Clicking a PK highlights every relationship pointing to it, and a PK+FK column highlights both directions.

**Independent Test**: Click a PK referenced by several FKs; all those lines are highlighted and no others; click an unreferenced PK and a plain column; nothing changes.

- [X] T009 [US2] In `table_component.dart`, extend the highlighted-edge derivation (T006) to include edges whose target table/column equals the selection, so PK clicks select all incoming edges and PK+FK columns select both sets (FR-002)
- [X] T010 [US2] In `table_component.dart`, verify that a click on an ineligible column, a border, a blank area or a line does not call `onColumnTap` and leaves an existing selection untouched (FR-007)

**Checkpoint**: PK and FK clicks both work.

---

## Phase 5: User Story 3 - Clear the highlight and keep it stable (Priority: P2)

**Goal**: The selection can be cleared with a second click or Esc, survives scrolling, and never goes stale.

**Independent Test**: Select, scroll both axes, run a schema command that removes the column, clear with a second click and with Esc (with and without Help open).

- [X] T011 [US3] In `editor_component.dart`, change the leave-key branch (Esc and `q` on empty input) to: `if (_popTopOverlay()) return true; else if (_selectedColumn != null) clear it with setState and return true; else component.onExit()` (FR-010, research D7)
- [X] T012 [US3] In `editor_component.dart`, validate the selection on every `build` against the current `schemaState`: clear `_selectedColumn` by assigning `null` directly (no `setState` inside `build`) when the table or column no longer exists or no edge ties to it (FR-009, research D6)
- [X] T013 [US3] Confirm that selection survives vertical and horizontal scrolling and that click mapping uses `skip` correctly when the horizontal offset is greater than 0 (FR-008); fix the mapping in `table_component.dart` if the click position is not relative to the line widget (fallback: `globalPosition` minus the canvas origin)

**Checkpoint**: all three stories work together.

---

## Phase 6: Polish & Cross-Cutting Concerns

- [X] T014 [P] Update `README.md` "Canvas navigation" area to document click-to-highlight (PK, FK, same click clears) and the Esc order; do not change the in-app Help (FR-014)
- [X] T015 Run `dart analyze` and confirm no new warnings versus the T001 baseline; confirm no Portuguese in code comments (skill: `dart-run-static-analysis`)
- [ ] T016 Validate manually following `quickstart.md` from `../dbs_schema_lazyforges`, never from the clone; also confirm the five graphical layout rules and the 1.0.4 scrolling (wheel, arrows, PageUp/PageDown, Left/Right) still work (FR-012), and check a self-referencing relationship and a column that is both PK and FK (SC-005)

---

## Dependencies & Execution Order

- T001 -> T002..T005 (T002 -> T003 -> T004; T005 after T002) -> US1 (T006 -> T007 -> T008) -> US2 (T009, T010) -> US3 (T011, T012 can start after T005; T013 after T004 and T008) -> Polish.
- T014 is parallel with any code task (different file).
- User stories share files, so they are implemented sequentially in priority order.

## Parallel Example

- T014 (`README.md`) can run while T006-T013 edit the Dart files.

## Implementation Strategy

- **MVP**: Phases 1-3 (FK click highlights one relationship).
- **Incremental**: add PK click (US2), then clearing/stability (US3), then README and manual validation.
- Do not commit, push or open a PR without the maintainer's confirmation; the version bump and `CHANGELOG.md` entry only with explicit approval.
