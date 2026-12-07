# Contract: commands and Help

## Commands
| Input | Result |
|-------|--------|
| `export` | `<project>.sql` (unchanged) |
| `export <name>` / `export <name>.sql` | `<name>.sql` (unchanged; `<name>` != `mermaid`) |
| `export mermaid` | `<project>.mmd` |
| `export mermaid <name>` / `export mermaid <name>.mmd` | `<name>.mmd` |
| `export mermaid.sql` | `mermaid.sql` (DDL escape for the reserved word) |

Messages (Portuguese): success `Diagrama Mermaid exportado em: <path>`; empty schema `Nada para exportar: o schema está vazio.` (no failure prefix); failure `Falha ao exportar diagrama Mermaid: <erro>` (never a stack trace).

## Mermaid output shape
```
erDiagram
    users {
        int id PK
        varchar_255 email "descricao"
    }
    orders {
        int id PK
        int user_id FK
    }
    users ||--o{ orders : "user_id"
```

## Help
- Tabs: `SQL | Export | Info`; first tab on open is SQL; clicking a label selects it.
- Keys (Help open, input empty): `Tab` switches to the next tab (Left/Right still pan the canvas); `Esc` and `q` close Help first.
- Clicking a command copies it to the input (same behavior as today).
- Info: `LazyForge v<appVersion>`, logo when it fits, navigation hints (no right-button drag hint).
- Consistency: `export mermaid` must appear in the Export tab, the usage text and the README.
