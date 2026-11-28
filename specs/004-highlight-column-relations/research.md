# Research: Highlight the relationships of a selected column

## D1 - Click position
- **Decision**: wrap each canvas line in `GestureDetector(onTapDown: ...)` and use `TapDownDetails.localPosition` (nocterm 0.8.0 provides `localPosition` and `globalPosition`).
- **Rationale**: matches the maintainer's option A; a single `MouseRegion` was rejected.
- **Alternatives**: one detector over the whole canvas (loses row mapping when the vertical scroll is applied by the parent); per-column components (rewrite of the character matrix).
- **Open risk**: confirm at implementation time (pty harness) that `localPosition` is relative to the line widget in cells. Fallback: derive from `globalPosition` minus the canvas origin.

## D2 - Mapping a click to a column
- **Decision**: while drawing tables, record a hit map `row y (canvas coords) -> list of (x range, table, column)` covering the box interior (`node.x + 1 .. node.x + width - 2`) of each column row (`node.y + 3 + index`). Click canvas x = `localPosition.dx.floor() + skip`.
- **Rationale**: the graph already knows positions; the horizontal crop `skip` (1.0.4) must be added back.
- **Notes**: only rows of eligible columns (FK, or PK referenced by an edge) select; others are ignored.

## D3 - Which edges are highlighted
- **Decision**: from `layout.edges`: edges where (source table, source column) equals the selection (FK click) or (target table, target column) equals it (PK click); case-insensitive. A column that is both gets both sets. No edges means the selection is invalid.
- **Rationale**: reuses the existing edge list and `edgeIndex`/color mapping.

## D4 - Drawing in front with heavy glyphs
- **Decision**: after the normal edge pass, a second pass over the highlighted `routedEdges` writes directly into the canvas (bypassing `drawAt` merge rules): `═` horizontal, `║` vertical, `╬` where highlighted lines of different orientation meet, corners `╔ ╗ ╚ ╝` derived from the directions of the two segments at each joint; arrowheads keep `^ v < >`. A parallel boolean matrix marks bold cells.
- **Rationale**: `drawAt` merges any crossing into `+` and keeps the first color, so it cannot put one line in front.
- **Safety**: cells inside any table rectangle are skipped, so highlighted lines never draw over a table box (FR-011).

## D5 - Bold rendering
- **Decision**: `_buildCanvasLine` splits runs by (color, bold); bold runs use `TextStyle(color: c, fontWeight: FontWeight.bold)`.

## D6 - Selection state and staleness
- **Decision**: `({String table, String column})? _selectedColumn` in the editor state (lowercase keys). The graph receives `selectedColumn` and `onColumnTap`. The editor validates the selection on every build against the current schema and clears it if the column or all its edges are gone.
- **Rationale**: commands mutate `schemaState` in place, so validating on build covers every command without hooks in the command providers.

## D7 - Esc and `q`
- **Decision**: in the existing leave-key branch: `if (_popTopOverlay()) return; else if (selection != null) clear; else onExit()`. `q` shares the branch, so it follows the same order.

## D8 - Scroll safety
- **Decision**: no new scroll views; the graph stays a `Column` of lines inside the single vertical `SingleChildScrollView`, with horizontal cropping done by `sublist(skip)`.
