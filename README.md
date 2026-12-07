# LazyForge

[![pub package](https://img.shields.io/pub/v/lazy_forge.svg)](https://pub.dev/packages/lazy_forge) ![License](https://img.shields.io/badge/license-MIT-blue.svg)

> Forge database schemas without leaving your terminal.

LazyForge is a keyboard-driven terminal IDE (TUI) for modeling relational schemas (PostgreSQL, MySQL, SQLite). The relationship graph updates on every command, and the result exports to SQL DDL or a Mermaid ER diagram. Inspired by LazyGit and LazyVim.

<img src="https://raw.githubusercontent.com/dte005/lazy_forges/master/.docs/readme/imgs/04-editor-graph.png" alt="LazyForge editor: schema sidebar, relationship graph and command input" width="100%" />

## Why LazyForge?

- Model a schema by typing commands, with no GUI and no mouse required.
- See tables and foreign keys drawn as a graph that refreshes after every command.
- Export when you are done: `.sql` DDL for your engine or a `.mmd` Mermaid diagram.
- It never connects to or runs anything on a real database: it only models and exports.

## Official links

- Project site: https://dte005.github.io/lazy_forges/
- Page documentation (database types): https://dte005.github.io/lazy_forges/#database-types
- Package on pub.dev: https://pub.dev/packages/lazy_forge
- Repository: https://github.com/dte005/lazy_forges

## Project media

<img src="https://raw.githubusercontent.com/dte005/lazy_forges/gh_page/assets/lazy_forge_sleep_icon.svg" alt="LazyForge — main icon" width="220" />

## Main capabilities

- Create, alter, and remove tables by command.
- Define columns with types per database engine.
- PK/FK relationships with graph visualization in the terminal.
- Engine selection (`postgres`, `mysql`, `sqlite`).
- Export schema to SQL DDL or a Mermaid ER diagram.
- Command history and productivity shortcuts in the editor.

## Getting started

### 1. Install and run

Requires the Dart SDK (^3.11.4).

```bash
dart pub global activate lazy_forge
# to execute
lazy_forge
```

Run it from the folder where you want your projects and exports to live: projects are saved under `./lazyforge_projects` and exports are written to the current directory.

### 2. Pick or create a project

<img src="https://raw.githubusercontent.com/dte005/lazy_forges/master/.docs/readme/imgs/01-project-picker.png" alt="LazyForge project picker" width="640" />

| Key | Action |
|---|---|
| `↑` / `↓` | Select a project |
| `Enter` | Open it |
| `N` | New project |
| `R` | Reload the list |
| `Esc` / `q` | Quit |

### 3. Model your schema

Type commands in the input at the bottom of the editor (`help` lists them all):

```text
create table users
add columns users id bigserial as pk; email varchar; created_at timestamptz
create table orders
add columns orders id bigserial as pk; user_id bigint; status enum options(pending|paid|shipped)
add fk orders user_id references users id
```

The sidebar and the graph update after each command.

### 4. Export

```text
export                  # writes <project>.sql (DDL for the selected engine)
export mermaid          # writes <project>.mmd (Mermaid erDiagram)
```

## Interface tour

| Area | What it does |
|---|---|
| **Sidebar (`SCHEMA`)** | Tables, columns, types and FK targets. Scrolls vertically. |
| **Graph canvas** | Tables as boxes with FK lines routed between them. Scrolls vertically and horizontally. |
| **Command input** | Where you type commands, spanning the full editor width. |
| **`[copy cmd]` `[copy msg]` `[help]`** | Clickable shortcuts: copy the current input text, copy the last feedback message, open Help. |
| **`sair` (top right)** | Quit the editor. |

## Local run (development)

```bash
dart pub get
dart run bin/lazy_forge.dart
```

With hot reload:

```bash
dart --enable-vm-service bin/lazy_forge.dart
```

## Releasing (maintainers)

Publishing to pub.dev is automated through GitHub Actions. Bump `version` in
`pubspec.yaml` (and `CHANGELOG.md`), merge to `master`, then push a matching tag:

```bash
git tag v1.0.2 && git push origin v1.0.2
```

The workflow fails if the tag differs from the `pubspec.yaml` version, and runs
`dart analyze` and `dart test tests` before publishing.

## Main commands

**Tables**
- `create table <table> [--autoincrement]`
- `delete table <table>` / `drop table <table>`
- `rename table <old> to <new>`

**Columns**
- `add column <table> <column> <type> [as pk] [options(v1|v2)] [description(text)]`
- `add columns <table> <col1 type [as pk] ...; col2 type ...>`
- `add column <column> type <type> to <table> [as pk] [options(v1|v2)] [description(text)]`
- `rename column <table> <old> to <new>`
- `alter column <table> <column> type <new_type> [options(v1|v2)]`
- `set pk <table> <column>`

**Relationships**
- `add fk <table> <column> references <ref_table> <ref_column>`

**Project and export**
- `set database <postgres|mysql|sqlite>`
- `show database` / `show types` / `show tables`
- `export [file_name.sql]` / `export mermaid [file_name]`
- `history` / `help`

## Help panel

`help` (or the `[help]` button) opens a panel with three tabs. Click a tab label or press `Tab` (command input empty) to switch; `Esc` closes it.

<img src="https://raw.githubusercontent.com/dte005/lazy_forges/master/.docs/readme/imgs/03-help-panel.png" alt="LazyForge Help panel, SQL tab" width="640" />

- **SQL**: commands that model the schema (click one to copy it to the input).
- **Export**: `export [file_name.sql]` (DDL) and `export mermaid [file_name]` (Mermaid ER).
- **Info**: LazyForge version, logo and navigation hints.

## Database types

`show types` opens a window with the column types available for the selected engine (`Esc` closes it). Change the engine with `set database <postgres|mysql|sqlite>`.

<img src="https://raw.githubusercontent.com/dte005/lazy_forges/master/.docs/readme/imgs/02-db-types.png" alt="LazyForge BD types window for PostgreSQL" width="240" />

Type reference: https://dte005.github.io/lazy_forges/#database-types

## Canvas navigation

- Click the arrow buttons (`▲ ▼ ◄ ►`) at the ends of the scrollbars to move the graph 3 lines/columns per click. A scrollbar only appears when the graph overflows on that axis.
- `PageUp` / `PageDown` scroll the graph vertically by one page; `Left` / `Right` scroll it horizontally while the command input is empty.

## Highlighting relationships

- Click a column row (name, type or tag) of a table in the graph to highlight its relationships: clicking a PK highlights every relationship that points to it, and clicking an FK highlights that FK's relationship. Highlighted lines are drawn on top, double-lined and bold, in their own color; the other lines do not change.
- Click the same column again, or press `Esc`, to clear the highlight. If Help or the database-types window is open, the first `Esc` only closes it.
- Columns without relationships are not selectable. The highlight is not saved in the project.

## Persistence and export

- Projects are saved automatically under `./lazyforge_projects` (current working directory).
- Exported files are written to the current directory: `export` writes `<name>.sql` (DDL) and `export mermaid` writes `<name>.mmd` (Mermaid `erDiagram`, renders in mermaid.live).
- Without a file name, both exports use the project name chosen at creation (e.g. `loja.sql`, `loja.mmd`). An explicit name wins. `mermaid` is reserved: use `export mermaid.sql` for a DDL file named `mermaid`.

## Supported databases

- PostgreSQL
- MySQL
- SQLite

## Roadmap and contributing

- Planned features and known bugs: [open issues](https://github.com/dte005/lazy_forges/issues).
- Work on your own branch and open a PR with `Closes #N`; never commit straight to `master`.
- Questions and ideas: join the Discord below.

## Discord
https://discord.gg/nZ53Ec6us

## License

MIT.
