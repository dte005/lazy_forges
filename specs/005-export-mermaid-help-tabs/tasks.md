# Tasks: Mermaid export and tabbed Help

**Input**: Design documents from `/specs/005-export-mermaid-help-tabs/`

**Prerequisites**: plan.md (required), spec.md (required), research.md, data-model.md, contracts/commands-and-help.md, quickstart.md

**Tests**: Not generated. The spec excludes automated tests; the maintainer will request them after the feature is finished. Validation is `dart analyze lib` plus the manual checks in quickstart.md.

**Organization**: Tasks are grouped by user story so each story can be implemented and checked independently.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependency on incomplete tasks)
- **[Story]**: User story the task belongs to (US1..US4)

## Path Conventions

- Editor and models: `lib/src/components/editor/`
- Storage: `lib/src/services/storage/`
- Project root files: `pubspec.yaml`, `README.md`

---

## Phase 1: Setup

**Purpose**: Dependency constraint and the single version constant used by the Info tab.

- [X] T001 Raise the nocterm constraint from `^0.8.0` to `^0.9.0` in `pubspec.yaml` and refresh `pubspec.lock` with `dart pub get` (FR-032; no other `pubspec.yaml` change)
- [X] T002 [P] Create `lib/src/app_version.dart` with `const String appVersion = '1.0.4';` and a comment that it must equal the `pubspec.yaml` version on each release (FR-028)

---

## Phase 2: Foundational

**Purpose**: Shared default-name rule. Both exports depend on it, so it blocks US1 and US2.

**CRITICAL**: No user story work starts before this phase is complete.

- [X] T003 Replace `_normalizeSqlFileName` in `lib/src/services/storage/project_storage.dart` with one private helper `_resolveExportFileName(String projectName, String? fileName, String extension)` that validates the project name, uses `fileName ?? projectName`, strips a trailing extension case-insensitively, validates the base with `^[a-zA-Z0-9_-]+$` and returns `<base>.<extension>`; keep the existing `.sql` error messages word for word (data-model.md, research.md R2)
- [X] T004 Update `exportDdl` in `lib/src/services/storage/project_storage.dart` to call `_resolveExportFileName(..., 'sql')`, so the DDL file name and content stay identical for every current input (FR-014, SC-003)

**Checkpoint**: `export`, `export <name>` and `export <name>.sql` behave as before.

---

## Phase 3: User Story 1 - Export the schema as a Mermaid diagram (Priority: P1) 🎯 MVP

**Goal**: `export mermaid [file_name]` writes `<name>.mmd` with a valid `erDiagram`.

**Independent Test**: Create 3 tables with PK and FK, run `export mermaid`, open the `.mmd` in mermaid.live and check tables, columns and relationships (quickstart.md step 1).

- [X] T005 [US1] Add `String toMermaidEr()` to `SchemaState` in `lib/src/components/editor/models/schema_model.dart`, next to `toSqlDdl`: entity blocks in table and column order, `PK`/`FK`/`PK, FK` markers, sanitized names and types (`varchar(255)` -> `varchar_255`, `numeric(10,2)` -> `numeric_10_2`), descriptions and enum options as a quoted comment with `"` replaced by `'` and line breaks replaced by a space, and one relationship line per FK as `<ref_table> ||--o{ <table> : "<fk_column>"` (contracts/commands-and-help.md, research.md R3/R4)
- [X] T006 [US1] Add `String exportMermaid(String projectName, SchemaState schemaState, {String? fileName})` to `lib/src/services/storage/project_storage.dart` next to `exportDdl`, using `_resolveExportFileName(..., 'mmd')`, and overwriting an existing file like `exportDdl` (FR-009, FR-010, spec edge cases)
- [X] T007 [US1] Add `_exportMermaidPattern = RegExp(r'^export\s+mermaid(?:\s+([a-zA-Z0-9_-]+(?:\.mmd)?))?$')` in `lib/src/components/editor/providers/commands_provider.dart`, checked before `_exportPattern`, and a handler that first checks `schemaState.tables.isEmpty` and returns `Nada para exportar: o schema está vazio.` without writing anything or using the failure prefix (FR-009), then returns `Diagrama Mermaid exportado em: <path>` on success or `Falha ao exportar diagrama Mermaid: <erro>` on failure (contracts/commands-and-help.md)
- [X] T008 [US1] Add `export mermaid [nome_arquivo]` to the usage text in `commands_provider.dart` (around line 746) next to the existing `export` entry (FR-016)

**Checkpoint**: `export mermaid` and `export mermaid <name>` produce a valid `.mmd`; the empty schema and invalid name messages appear in Portuguese.

---

## Phase 4: User Story 2 - Keep the SQL export working and named consistently (Priority: P1)

**Goal**: The reserved word `mermaid` is handled only by the Mermaid form; the DDL export keeps its output.

**Independent Test**: In a project named `loja`, run `export` and `export mermaid`; expect `loja.sql` and `loja.mmd`; run `export mermaid.sql` and expect `mermaid.sql`.

- [X] T009 [US2] Verify in `commands_provider.dart` that `export mermaid.sql` and `export mermaidx` do not match `_exportMermaidPattern` and still fall through to `_exportPattern`; also check how `export Mermaid` and extra spaces are matched (same rules as the other export forms, spec edge cases); fix the order or regex only if they do not (FR-012, research.md R1)
- [X] T010 [P] [US2] Verify that `toSqlDdl` in `schema_model.dart` and the DDL path in `project_storage.dart` are byte-identical to `master` for the same input (FR-013, SC-003); revert any unintended change

**Checkpoint**: DDL behavior unchanged; `mermaid` is a reserved export word.

---

## Phase 5: User Story 3 - Find commands faster in a tabbed Help (Priority: P2)

**Goal**: The Help panel has the tabs SQL, Export and Info, with click and keyboard switching.

**Independent Test**: Open Help, confirm SQL is shown first, switch to Export and Info by click and by keyboard, click a command to copy it, close with Esc.

- [X] T011 [US3] Replace `_helpCommandTemplates` in `lib/src/components/editor/editor_component.dart` with `_sqlHelpCommands` (the same list minus `export`) and `_exportHelpCommands` (`export [file_name.sql]` and `export mermaid [file_name]`, each with a Portuguese description and output extension) (FR-016, FR-022)
- [X] T012 [US3] Add `int _helpTab` state in `editor_component.dart`, set to 0 each time Help opens, and wire it into the existing open/close helpers (FR-020)
- [X] T013 [US3] Build the tab bar (`SQL`, `Export`, `Info`) in `_buildHelpWindow` with `GestureDetector` labels that set `_helpTab`, reusing `_buildOpaquePanel` and the existing close behavior (FR-020, FR-021, FR-024)
- [X] T014 [US3] Extend `_handleCommandInputKeyEvent` in `editor_component.dart`: while Help is open and the input is empty, Tab switches to the next tab (wrapping from Info to SQL); Left/Right keep panning the canvas unchanged; Esc and `q` keep the existing order (FR-024, FR-025, research.md R5)
- [X] T015 [US3] Fix the Mouse hint in the Help: remove `botao direito arrasta` and describe only today's behavior (FR-027)
- [X] T016 [US3] Constrain the Help panel width to `min(70, available width)` and make the tab content area vertically scrollable when the terminal is short, keeping every tab's content inside `_buildOpaquePanel` so it does not overflow at 80x24 (FR-026, SC-006, research.md R9)

**Checkpoint**: Help opens on SQL; tabs switch by click and keys; the BD types panel is untouched.

---

## Phase 6: User Story 4 - See the LazyForge identity and version (Priority: P3)

**Goal**: The Info tab shows `LazyForge v<version>`, the terminal logo and the navigation hints.

**Independent Test**: Open Help, go to Info, confirm the version and the logo fit inside the panel.

- [X] T017 [US4] Build the Info tab content in `editor_component.dart`: `LazyForge v$appVersion` (import `lib/src/app_version.dart`) and the existing navigation hints (history, PageUp/PageDown, arrows, Ctrl+C, Ctrl+E, ESC) (FR-023, FR-028)
- [X] T018 [US4] Draw the anvil mascot as a static `const` in `editor_component.dart` (or a private const block there) using half blocks `▀ ▄ █`, amber body, dark eyes and base lines, cyan `z z Z`; about 20 columns by 10 rows, no image loading and no new dependency (FR-030)
- [X] T019 [US4] Show the logo only when the panel inner width fits it; otherwise show only the version text, never a clipped logo (FR-031)

**Checkpoint**: Info tab shows the version, the logo (when it fits) and the hints.

---

## Phase 7: Polish & Cross-Cutting Concerns

- [X] T020 [P] Update `README.md`: document `export mermaid [file_name]`, the default file name rule shared by both exports, and the Help tabs SQL, Export and Info (constitution: update README when commands or behavior change)
- [X] T021 Run `dart pub get`, `dart analyze lib` and `dart test tests` (SC-008, FR-033) and fix any issue introduced by this feature; format only the changed files with `dart format <file>` (not the whole `lib/`, which reformats unrelated files)
- [X] T022 Manual validation in `../dbs_schema_lazyforges` following quickstart.md steps 1-5 (maintainer step; run the TUI only from that directory)

---

## Dependencies & Execution Order

- **Setup (Phase 1)**: No dependencies. T001 and T002 are independent.
- **Foundational (Phase 2)**: T003 before T004. Blocks US1 and US2.
- **US1 (Phase 3)**: After Phase 2. T005 and T006 are in different files conceptually but T006 calls T005, so T005 first; T007 after T006; T008 after T007 (same file).
- **US2 (Phase 4)**: After US1 (it verifies the parsing order added in T007).
- **US3 (Phase 5)**: Depends only on T001 and T002. It touches only `editor_component.dart`, so it can run in parallel with US1 (`[P]` across stories), but T011-T016 are sequential inside that file.
- **US4 (Phase 6)**: After US3 (same file, needs the tab structure) and T002.
- **Polish**: After all stories.

### Parallel Opportunities

- T001 and T002 (different files).
- US1 work (`schema_model.dart`, `project_storage.dart`, `commands_provider.dart`) can run alongside US3 (`editor_component.dart`).
- T010 and T020 are independent of the other tasks in their phases.

## Implementation Strategy

### MVP first
1. Phase 1 and Phase 2.
2. Phase 3 (US1): `export mermaid` works end to end; validate with mermaid.live.
3. Phase 4 (US2): confirm nothing regressed in the DDL export.
4. Then Help tabs (US3) and Info (US4).

### Incremental delivery
Each phase is a checkpoint: stop after any checkpoint and validate before continuing.

## Notes

- Commit only with maintainer confirmation; the branch is `i8/export-mermaid` and the PR uses `Closes #18`.
- The version constant (T002) must match `pubspec.yaml` on release; this feature does not bump the version.

## Phase 8: Convergence

- [X] T023 Make the existing suite pass with the scrollable tabbed Help: `tests/features/editor_chrome_visual_test.dart` ("overlays are opaque and close most recent first") expects `show tables` visible in the Help at 110x34, which now sits below the fold of the SQL tab; adjust the test (maintainer approval required) or the Help height so `dart test tests` passes per FR-033 / SC-008 (partial)
- [X] T024 Review or revert the reworded empty-file-name error in `ProjectStorage._resolveExportFileName` (now "Nome de arquivo inválido." instead of the SQL-specific text) to keep the DDL export behavior unchanged per FR-013 (unrequested)
