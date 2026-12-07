## 1.1.4

- Graph: click a column row (name, type or tag) to highlight its relationships.
  A PK highlights every relationship that points to it; an FK highlights its
  own relationship. Highlighted lines are drawn on top, double-lined and bold.
  Click the same column again or press `Esc` to clear (not saved in the project).
- Export: new `export mermaid [file_name]` command writes a Mermaid `erDiagram`
  to `<name>.mmd`; `export` keeps writing the SQL DDL to `<name>.sql`.
- Help: the panel now has three tabs (SQL, Export, Info). Click a tab or press
  `Tab` with the command input empty to switch.
- Help: the Info tab shows the LazyForge version.
- Docs: README rewritten with screenshots, a getting-started flow, an interface
  tour and grouped command reference.

## 1.0.4

- Fix: the editor canvas did not move with the scrollbar arrows, PageUp/PageDown
  or the mouse wheel (nested viewports dropped the vertical scroll offset).
- Editor: horizontal scrolling now crops the graph inside a single viewport.
- Editor: right-button drag panning was removed.

## 1.0.3

- Fix: navigating large schemas on the editor canvas (regression from 1.0.2,
  where the scrollbars were visual only and Ctrl+arrows were intercepted by
  some systems).
- Editor: clickable arrow buttons (▲ ▼ ◄ ►) on both scrollbars scroll the graph
  3 lines/columns per click; a scrollbar is hidden when the graph fits.
- Editor: hold the right mouse button and drag to pan the graph (depends on
  the terminal forwarding right-button drag events).
- Editor: PageUp/PageDown scroll vertically; Left/Right scroll horizontally
  while the command input is empty.
- Editor: Ctrl+arrows scrolling was removed; Help and README updated.

## 1.0.2

- Editor: vertical scrollbars on the sidebar and the graph canvas, plus a
  horizontal scroll indicator, so large schemas are easier to navigate.
- Editor: long sidebar entries now wrap instead of being cut off.
- Editor: Help and database-types panels are opaque, no longer show the graph
  through them, and can be open at the same time (Esc closes the latest one).
- Navigation: leaving the editor (`sair`, Esc or `q` on an empty input) returns
  to the main menu instead of closing the app.
- Main menu: visible quit control; `sair`, Esc and `q` close the app from there.
- Automated publishing to pub.dev via GitHub Actions on version tags.
- Added automated tests for the new editor and menu behavior.

## 1.0.1

- Fixes terminal corruption on exit (Ctrl+C, ESC, quit button):
  replaces `exit(0)` with nocterm's `shutdownApp()`.

## 1.0.0

- Initial version.
