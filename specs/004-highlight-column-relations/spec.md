# Feature Specification: Highlight the relationships of a selected column

**Feature Branch**: `004-highlight-column-relations`

**Created**: 2026-11-28

**Status**: Planned

**Constitution note**: Principle IV (keyboard primary) is satisfied because the highlight is a visual aid on top of the graph, not an essential modeling flow; the modeling commands stay fully keyboard-driven. Principle VIII is satisfied because the only change to an existing interaction (Esc/`q` clearing an active selection before leaving the editor) is declared and justified in FR-010.

**Source issue**: To be created (feat: destacar relações da coluna selecionada)

**Input**: User description: "Highlight the relationships of a selected column on the editor graph canvas. Why: in schemas with many crossing relationship lines, it is hard to find which lines connect which tables. The user wants to click a column and immediately see its relationships. Clicking a PK or FK column row on a table box selects it. Clicking a PK highlights all relationships that point to it; clicking an FK highlights only that FK's relationship. Highlighted lines are drawn in front of the others, heavier (double-line characters, bold) and keep the relationship's own color. Other relationships are not changed. One selection at a time; clicking the same column again or pressing Esc clears it (if an overlay is open, the first Esc closes the overlay). Clicking a column without relationships does nothing. The selection survives scrolling and is cleared when it no longer exists. Out of scope: dimming other relationships, multiple selection, keyboard-only selection, persistence, layout/routing changes, Help panel changes."

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Highlight a relationship by clicking its FK column (Priority: P1)

As a developer reading a crowded schema graph, I want to click a foreign-key column and see the line that connects it to its referenced table stand out, so I can follow that relationship without tracing it by eye through crossing lines.

**Why this priority**: This is the core problem: finding which tables a relationship connects. The FK click is the most direct way to ask "where does this column point to?".

**Independent Test**: Open a project with several relationships, click an FK column row, and confirm only that relationship's line becomes heavier, bold, and in front, in its own color, while every other line looks exactly as before.

**Acceptance Scenarios**:

1. **Given** a graph with relationships, **When** the user clicks anywhere on an FK column row (name, type, or tag), **Then** the relationship line from that FK column to the referenced PK column is drawn with heavier double-line characters in bold, in that relationship's own color.
2. **Given** a highlighted line crosses another relationship line, **When** the graph is drawn, **Then** the highlighted line is drawn in front at the crossing.
3. **Given** a column is selected, **When** the user looks at the other relationship lines, **Then** they look exactly as they did before the click (same characters, same colors, no dimming).
4. **Given** a selected FK, **When** the user clicks a different PK or FK column, **Then** the previous highlight disappears and only the new one is shown.

---

### User Story 2 - Highlight all relationships of a PK by clicking it (Priority: P1)

As a developer, I want to click a primary-key column and see every relationship that points to it, so I can understand which tables depend on that table.

**Why this priority**: It answers the reverse question ("who references this table?"), which is just as hard to answer visually in a dense graph.

**Independent Test**: Click a PK that is referenced by several FKs and confirm every relationship pointing to it is highlighted, and no others.

**Acceptance Scenarios**:

1. **Given** a PK referenced by several FK columns, **When** the user clicks the PK column row, **Then** all relationships that point to that PK are highlighted the same way as in User Story 1, each in its own color.
2. **Given** a PK that is not referenced by any FK, **When** the user clicks it, **Then** nothing is selected and nothing changes on screen.
3. **Given** a column that is neither a referenced PK nor an FK, **When** the user clicks it, **Then** nothing is selected and nothing changes.

---

### User Story 3 - Clear the highlight and keep it stable (Priority: P2)

As a developer, I want to clear the highlight easily and trust it stays correct while I scroll or keep modeling, so it helps instead of getting in the way.

**Why this priority**: A highlight that cannot be removed, or that goes stale, would make the graph misleading.

**Independent Test**: Select a column, scroll both axes, run a schema command, then clear with a second click and with Esc.

**Acceptance Scenarios**:

1. **Given** a selected column, **When** the user clicks the same column again, **Then** the selection is cleared and the graph looks as before.
2. **Given** a selected column and no overlay open, **When** the user presses Esc, **Then** the selection is cleared and the editor stays open.
3. **Given** a selected column and the Help or database-types overlay open, **When** the user presses Esc, **Then** only the overlay closes and the selection stays; a second Esc clears the selection.
4. **Given** no selection and no overlay open, **When** the user presses Esc, **Then** the editor leaves exactly as it does today.
5. **Given** a selection, **When** the user scrolls the canvas vertically or horizontally, **Then** the highlight stays on the same relationships and later clicks still hit the column that is drawn under the pointer.
6. **Given** a selection, **When** a schema command removes the selected column or all its relationships (or renames them so they no longer exist), **Then** the selection is cleared and nothing stale is drawn.

---

### Edge Cases

- A self-referencing relationship (a table whose FK points to its own PK) highlights like any other relationship.
- A column that is both a PK and an FK: clicking it highlights both its outgoing relationship and the relationships that point to it.
- A click on a border, a blank area, or a relationship line (not a column row) does nothing and does not clear an existing selection.
- Horizontal scrolling shifts what is under the pointer: the click maps to the column visually under the pointer, not to the unscrolled position.
- Very long column labels that are shortened on screen are still clickable on the visible part of the row.
- A highlighted line must still stay in the free space between tables and never draw over a table box.
- A schema with no relationships: clicking any column does nothing.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: Clicking any part of a column row inside a table box on the graph (name, type, or tag) MUST select that column when it is an FK or a PK referenced by at least one FK.
- **FR-002**: Clicking a PK MUST highlight all relationships that point to it. Clicking an FK MUST highlight only the relationship of that FK. A column that is both MUST highlight both its outgoing and incoming relationships.
- **FR-003**: A highlighted relationship MUST be drawn on top of all other lines (in front where lines cross) using heavier double-line characters and bold text, keeping the relationship's own color; its arrowhead MUST stay and be bold.
- **FR-004**: Relationships that are not selected MUST look exactly as they do today (no dimming, no color change, no character change).
- **FR-005**: Only one column MAY be selected at a time; clicking another eligible column MUST move the selection to it.
- **FR-006**: Clicking the selected column again MUST clear the selection.
- **FR-007**: Clicking a column that is not an FK and is not a PK referenced by any FK MUST select nothing and change nothing; clicking a border, blank area, or line MUST NOT change the selection.
- **FR-008**: The selection MUST persist while the user scrolls the canvas in either axis, and clicks MUST always map to the column drawn under the pointer, including when the canvas is scrolled horizontally.
- **FR-009**: After any schema command, the selection MUST be cleared if the selected column or every relationship it highlighted no longer exists; otherwise the highlight MUST reflect the current relationships of that column.
- **FR-010**: Esc MUST act in this order: (1) if the Help or database-types overlay is open, close the most recently opened overlay only (existing behavior); (2) otherwise, if a column is selected, clear the selection and stay in the editor; (3) otherwise leave the editor as today. The `q` key on an empty command input, which already behaves as Esc, MUST follow the same order.
- **FR-011**: Highlighted lines MUST NOT cross or draw over any table box and MUST respect the five graphical layout rules.
- **FR-012**: The highlight MUST NOT break canvas scrolling (wheel, scrollbar arrows, PageUp/PageDown, Left/Right) and MUST NOT reintroduce nested scrolling regions that made the canvas stop moving in 1.0.3.
- **FR-013**: The selection MUST NOT be saved to the project file; existing project files MUST keep opening and producing the same result.
- **FR-014**: The `README.md` MUST document click-to-highlight and the Esc behavior. The in-app Help panel MUST NOT change.

### Key Entities

- **Selected column**: the single column (table plus column name) currently chosen by the user, or none. It is transient UI state, never saved.
- **Relationship (edge)**: a foreign key from a source column to a referenced PK column, drawn as a colored line with an arrowhead; the highlight applies to the edges tied to the selected column.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: On a schema with at least 10 tables and crossing relationship lines, a user can identify the two tables connected by a given FK in under 5 seconds after one click, without tracing the line by hand.
- **SC-002**: After a click on a PK, 100% of the relationships that point to it are highlighted and 0 other relationships change their appearance.
- **SC-003**: Selecting, scrolling both axes, and clearing leaves the graph visually identical to the original in 100% of tested cases.
- **SC-004**: Pressing Esc with a selection and no overlay never closes the editor; pressing Esc with no selection behaves exactly as before.
- **SC-005**: A manual run on the maintainer's real terminal confirms clicking, highlighting, scrolling with a selection, and clearing.

## Assumptions

- The graph is drawn as text characters, so "heavier" means double-line characters plus bold, not a larger stroke.
- Left-button clicks are used; other buttons do nothing.
- The highlight does not dim or restyle anything else, as requested.
- The `q` key on an empty input follows the same order as Esc (an assumption made for consistency, so that `q` does not unexpectedly leave the editor while a highlight is active).
- Clicks inside the canvas are reported in the same coordinates in which the graph is drawn; the horizontal scroll introduced in 1.0.4 (the graph crops its own leading columns) must be accounted for when mapping a click to a column.
- No new dependencies are required.
- Manual validation runs in `../dbs_schema_lazyforges`, never from the repository clone.

## How to Validate Manually

1. From `../dbs_schema_lazyforges`, open a project with several tables and crossing relationships (for example `schema_relacoes`).
2. Click an FK column row: confirm only its line becomes bold and double-lined, in front, in its own color.
3. Click a PK referenced by several FKs: confirm all those lines are highlighted and no others.
4. Click another column, then the same column again, and confirm the selection moves and then clears.
5. Select a column, scroll both axes (wheel, arrows, PageDown, Left/Right) and confirm the highlight stays and clicks hit the column under the pointer.
6. Select a column, open Help, press Esc twice: first closes Help, second clears the selection; press Esc once more with nothing selected and confirm the editor leaves as before.
7. Run a command that removes the selected column or table and confirm the selection disappears.

## Out of Scope

- Dimming or restyling the non-selected relationships.
- Selecting more than one column at a time.
- Keyboard-only selection of columns.
- Persisting the selection in the project file.
- Changes to the graph layout or routing.
- Changes to the in-app Help panel.

## Constraints

- TUI uses `nocterm` only; no new dependencies.
- Specs, docs, and code comments in English; any user-facing text in Portuguese.
- The graph stays a single vertical scroll region, with horizontal scrolling done by cropping inside the graph; do not nest a horizontal scroll view inside the vertical one.
- Do not change `pubspec.yaml` or `CHANGELOG.md` without the maintainer's approval.

## Maintainer Direction (for planning)

- Chosen approach: each rendered canvas line of the graph reports the click position (x, y) in canvas coordinates; the graph already knows where every column is drawn and maps the click to a column. The horizontal crop offset is added back to x. A single mouse region over the whole canvas and a rewrite of the character-matrix drawing into per-column components were rejected.
- The selected column lives in the editor state and is passed to the graph, which draws the selected relationships last.
