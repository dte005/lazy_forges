# Data Model: Highlight the relationships of a selected column

No persisted data. All state is transient UI state.

| Name | Where | Shape | Rules |
|------|-------|-------|-------|
| Selected column | `_EditorComponentState` | `({String table, String column})?` (lowercase) | One at a time; set by click on an eligible column; same column again or Esc clears; validated every build |
| Highlighted edges | derived in the graph | subset of `GraphLayoutResult.edges` | FK click: its own edge; PK click: all edges targeting it; both for PK+FK |
| Column hit map | derived in the graph, per build | `Map<int row, List<({int x1, int x2, String table, String column})>>` | Canvas coordinates (after offsets, before horizontal crop) |
| Bold matrix | derived in the graph, per build | `List<List<bool>>` same size as the canvas | True only for heavy cells |

Existing models (`SchemaState`, `TableDef`, `ColumnDef`, `ForeignKeyDef`, project JSON) are unchanged.
