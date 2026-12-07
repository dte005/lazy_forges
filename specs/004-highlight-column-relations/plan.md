# Implementation Plan: Highlight the relationships of a selected column

**Branch**: `004-highlight-column-relations` | **Date**: 2026-11-28 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `/specs/004-highlight-column-relations/spec.md`

## Summary

Clicking a PK or FK column row on the graph selects it, and the relationships
tied to it are redrawn last with heavy double-line glyphs in bold, keeping the
relationship color. The selected column is transient editor state passed to
`TableGraphLayoutComponent`. Each rendered canvas line gets a
`GestureDetector(onTapDown)`; the graph maps the click (x + horizontal crop
`skip`, y = row) to a column using a hit map built while it draws the tables.
Esc/`q` gain one step: clear the selection after overlays and before leaving.
UI-only; layout, routing, parsing, storage and Help are untouched.

## Technical Context

**Language/Version**: Dart (SDK ^3.11.4)

**Primary Dependencies**: `nocterm` 0.8.0 only (no new dependencies)

**Storage**: N/A (selection is never persisted)

**Testing**: `dart test tests` only if the maintainer asks; manual validation in `../dbs_schema_lazyforges`

**Target Platform**: Any terminal with basic mouse reporting

**Project Type**: CLI/TUI application

**Performance Goals**: One extra pass over the selected edges per build; no extra layout pass

**Constraints**: nocterm-only; keep the five graphical layout rules; no nested horizontal scroll view (1.0.4 fix); Portuguese user text; English comments; Help panel unchanged

**Scale/Scope**: `table_component.dart`, `editor_component.dart`, `README.md`

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Principle | Status | Notes |
|-----------|--------|-------|
| I. Interface in service of decisions | PASS | Directly solves "find which tables a relationship connects" |
| II. Commands that speak SQL | PASS (N/A) | No command change |
| III. Portable output | PASS (N/A) | No file/DDL change |
| IV. Terminal end to end | PASS | Visual aid only; no essential flow needs the mouse |
| V. Perceived speed | PASS | Edge filtering and one overlay pass per build |
| VI. Trust from the first command | PASS | Stale selections are cleared, never drawn |
| VII. Deliberate simplicity | PASS | One nullable state field, one callback, one draw pass; no new abstractions |
| VIII. Stability of what ships | PASS (declared change) | Only Esc/`q` ordering changes while a selection exists (spec FR-010); unselected rendering stays identical |

**Post-design re-check**: PASS. No violations.

## Project Structure

### Documentation (this feature)

```text
specs/004-highlight-column-relations/
├── plan.md
├── research.md
├── data-model.md
├── quickstart.md
├── contracts/ui-contract.md
└── tasks.md             # /speckit-tasks (not created here)
```

### Source Code (repository root)

```text
lib/src/components/editor/
├── editor_component.dart                      # selection state, Esc/q, wiring
└── components/table/table_component.dart      # hit map, heavy pass, line taps
README.md                                      # click-to-highlight + Esc
```

**Structure Decision**: No new files in `lib/`; no barrels; routing and layout
files are read-only inputs.

## Complexity Tracking

No violations.
