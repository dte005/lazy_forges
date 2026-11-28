# Research: Mermaid export and tabbed Help

## R1. Parsing `export mermaid`
- **Decision**: Add `_exportMermaidPattern = r'^export\s+mermaid(?:\s+([a-zA-Z0-9_-]+(?:\.mmd)?))?$'`, matched **before** `_exportPattern`. `_exportPattern` is untouched.
- **Rationale**: `export mermaid.sql` and `export mermaidx` do not match the new pattern (no whitespace/end after `mermaid`), so they fall through to the DDL pattern exactly as today. Zero risk for current forms.
- **Alternatives**: One merged regex with alternation (harder to read, risks changing current matches).

## R2. Shared default name
- **Decision**: In `ProjectStorage`, one private `_resolveExportBaseName(projectName, fileName, extension)` that validates the project name with `_validateProjectName`, takes `fileName ?? cleanProjectName`, strips a trailing extension (case-insensitive) and validates with `_projectNamePattern`, returning `<base>.<ext>`. `exportDdl` and `exportMermaid` both call it; the old `_normalizeSqlFileName` is replaced by it with identical results and messages for `.sql`.
- **Rationale**: One rule, only the extension differs (FR-014). The DDL error messages stay the same.
- **Alternatives**: Duplicate normalization per export (can diverge).

## R3. Mermaid identifier and type sanitization
- **Decision**: Names (tables, columns) and types are normalized to `[A-Za-z0-9_]`: any other character becomes `_`; a leading digit gets a `_` prefix; an empty result becomes `_`. Types additionally: parentheses and commas become `_` and runs of `_` collapse, trailing `_` trimmed (`varchar(255)` -> `varchar_255`, `numeric(10,2)` -> `numeric_10_2`). Enum columns use the type `enum` and the options go into the comment. Descriptions and enum options go in the trailing quoted comment `"..."`, with `"` replaced by `'` and line breaks by a space.
- **Rationale**: Mermaid `erDiagram` attribute types and names accept only word-like tokens; the comment string accepts any text without double quotes.
- **Alternatives**: Quote everything (not supported for types/names in all Mermaid versions).

## R4. Relationship line
- **Decision**: For each FK on table T referencing R: `R ||--o{ T : "<fk column>"`, emitted after all entity blocks, in table then FK order. A missing referenced table is still emitted with its sanitized name (Mermaid creates an empty entity), matching the DDL which also emits unresolved references.
- **Rationale**: Deterministic, covers self-references and multiple FKs (each line has its own label).

## R5. Tab-switch keys
- **Decision**: With the Help open and an empty input, `Tab` switches to the next tab (wrapping from Info back to SQL). Left/Right keep panning the canvas exactly as today (maintainer decision). Esc/`q` behavior unchanged.
- **Rationale**: nocterm's `TextField` runs `onKeyEvent` first and does not consume Tab (`text_field.dart:362-376`), so `_handleCommandInputKeyEvent` can intercept it. Tab has no existing shortcut in the editor, so there is no conflict and no behavior change outside the Help.
- **Alternatives**: Left/Right (rejected: they pan the canvas today); a Ctrl shortcut (less discoverable).

## R6. Version constant
- **Decision**: `lib/src/app_version.dart` with `const String appVersion = '1.0.4';` and a comment that it must equal the `pubspec.yaml` version on each release. Info tab shows `LazyForge v$appVersion`.
- **Rationale**: No runtime access to `pubspec.yaml` in a globally activated package; avoids reading files or new dependencies.

## R7. Help command source of truth
- **Decision**: Replace `_helpCommandTemplates` with two lists, `_sqlHelpCommands` (current list minus `export`) and `_exportHelpCommands` (`export [file_name.sql]`, `export mermaid [file_name]`, each with a Portuguese description line). The `export` template copied to the input stays `export`/`export mermaid` (without the optional brackets). The usage text in `commands_provider.dart` gets `export mermaid [nome_arquivo]` next to the existing `export` entry. The mismatch risk is documented in the contract file.
- **Rationale**: Commands stay in one place per concern; the usage text lives in the provider (parsing rule: UI does not own command text).

## R8. Logo
- **Decision**: A `const List<List<_LogoCell>>`-free approach: a list of rows, each row a list of `(String text, Color color)` segments built with half blocks (`▀ ▄ █`) and `Row` of `Text` widgets, about 20x10. Shown only when the panel inner width is >= 22 and the available height allows; otherwise only the version line is shown.
- **Rationale**: Static, no assets, no dependency (FR-030/031).

## R9. Narrow terminals and opacity
- **Decision**: Panel width stays 70, capped to the available width (`min(70, available)`); the tab bar and content are inside `_buildOpaquePanel`; long lines are clipped by the panel and the commands list is vertically scrollable if the height is small.
- **Alternatives**: Wrapping each line (larger change); deferred unless manual validation shows overflow.

## R10. nocterm 0.9.0
- **Decision**: Raise the constraint to `^0.9.0` and refresh `pubspec.lock`. Verified in temporary copies of `master` and `dev`: `pub get`, `dart analyze lib` and `dart test tests` pass (the 2 workspace tests pass when the sibling `dbs_schema_lazyforges` exists).
- **Risk**: Feature 004 (on `dev`) imports `nocterm/src/framework/terminal_canvas.dart`; it worked on 0.9.0 but is internal API. This branch does not contain 004.
