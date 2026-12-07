# UI Contract: column highlight

## Component API (`TableGraphLayoutComponent`)
- New optional `selectedColumn` (`({String table, String column})?`, default null: rendering is identical to 1.0.4).
- New optional `onColumnTap(String table, String column)`; called when a click lands on an eligible column row (FK, or PK referenced by an edge). Ignored for any other click.

## Interaction
| Input | Condition | Result |
|-------|-----------|--------|
| Left click on an eligible column row | any | selection = that column (same column again: cleared) |
| Click on an ineligible column, border, blank area or line | any | nothing changes |
| Esc / `q` (empty input) | overlay open | closes the most recent overlay only |
| Esc / `q` (empty input) | no overlay, selection set | clears the selection, editor stays |
| Esc / `q` (empty input) | no overlay, no selection | leaves the editor as today |

## Rendering
- Highlighted edges: `═ ║ ╬ ╔ ╗ ╚ ╝`, bold, relationship color, drawn after all other lines; arrowheads `^ v < >` bold.
- Other edges and all table boxes: byte-for-byte identical to the unselected rendering.
- Never drawn inside a table rectangle.

## Not changed
In-app Help text, scrollbars, keyboard shortcuts other than the Esc/`q` order, project JSON.
