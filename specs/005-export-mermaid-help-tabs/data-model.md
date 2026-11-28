# Data Model: Mermaid export and tabbed Help

No persisted data changes. Existing JSON projects load unchanged.

## Mermaid diagram (generated, transient)
- Source: `SchemaState` (`TableDef` -> `ColumnDef`, `ForeignKeyDef`).
- Entity block per table in schema order; attribute per column in column order: `<type> <name> [PK|FK|PK, FK] ["comment"]`.
- Relationship per FK in table then FK order: `<ref_table> ||--o{ <table> : "<fk_column>"`.
- A column is `FK` when a `ForeignKeyDef` on its table has the same `columnName`.
- Empty schema -> nothing is written.

## Export file name rule (single helper in `ProjectStorage`)
- Input: project name (validated), optional explicit name, extension (`sql` or `mmd`).
- Output: `<base>.<ext>` in the current directory; `<base>` = explicit name (extension stripped, case-insensitive) or the project name; allowed `^[a-zA-Z0-9_-]+$`.

## Help tab state (UI only)
- `_helpTab`: index 0 (SQL), 1 (Export), 2 (Info); reset to 0 each time Help opens; never persisted.

## Version
- `appVersion` constant in `lib/src/app_version.dart`.
