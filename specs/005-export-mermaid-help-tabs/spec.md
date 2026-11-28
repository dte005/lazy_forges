# Feature Specification: Mermaid ER export and tabbed Help panel

**Feature Branch**: `i8/export-mermaid`

**Created**: 2026-11-28

**Status**: Implemented

**Source issue**: #18 (dte005/lazy_forges) — `[feature] Exportar diagrama Mermaid ER`

**Constitution note**: The Mermaid export is additive. The only changes to existing behavior are declared and justified here: `mermaid` becomes a reserved word of the `export` command (FR-012) and the Help panel changes from a single list to three tabs (FR-020..FR-028). The Help panel change is explicitly approved by the maintainer.

**Input**: User description: "Export the schema as a Mermaid ER diagram file, and reorganize the Help panel into tabs (SQL, Export, Info). New command `export mermaid [file_name]` writes `<file_name>.mmd` with a Mermaid `erDiagram` (tables, columns with types, PK/FK markers, one relationship per foreign key, valid in mermaid.live). When no name is given, both `export` and `export mermaid` use the project name chosen at creation, so the files are `<project>.sql` and `<project>.mmd`. `mermaid` becomes a reserved word of the export command; `export <name>` and `export <name>.sql` keep generating DDL exactly as today. An empty schema writes nothing and says so. The Help panel gets three tabs: SQL (modeling commands), Export (DDL and Mermaid), Info (version and the LazyForge logo drawn in the terminal), switchable by click and keyboard. The right-button-drag hint is removed because that feature no longer exists. Out of scope: PNG/SVG/PlantUML, changing the DDL output, importing diagrams, previewing diagrams, partial export, tabs in the BD types panel."

## Clarifications

### Session 2026-11-28

- Q: O upgrade do nocterm 0.9.0 vai junto com a 005 ou em PR separado? → A: Junto, na mesma branch/PR (`Closes #18`).

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Export the schema as a Mermaid diagram (Priority: P1)

As a developer who models a schema in LazyForge, I want to export it as a Mermaid ER diagram file so I can share it with my team, paste it into documentation or review it in a pull request, without needing LazyForge to look at it.

**Why this priority**: This is the issue's core value. Without it nothing in this feature is delivered.

**Independent Test**: Create 3 tables with PKs and FKs, run `export mermaid`, open the generated `.mmd` file in mermaid.live and confirm that tables, columns and relationships are drawn without errors.

**Acceptance Scenarios**:

1. **Given** a schema with tables, PKs and FKs, **When** the user runs `export mermaid`, **Then** a `.mmd` file is written in the current directory containing a valid `erDiagram` and the user sees a Portuguese success message with the full path.
2. **Given** a project created with the name `loja`, **When** the user runs `export mermaid` without a name, **Then** the file is `loja.mmd`.
3. **Given** the same project, **When** the user runs `export mermaid pedidos` or `export mermaid pedidos.mmd`, **Then** the file is `pedidos.mmd`.
4. **Given** a table `orders` with FK `user_id` referencing `users.id`, **When** the diagram is exported, **Then** it contains a relationship where `users` is the "one" side and `orders` is the "many" side, labeled with the FK column name.
5. **Given** a column that is both PK and FK, **When** the diagram is exported, **Then** the column is marked with both markers.
6. **Given** column types such as `varchar(255)` or `numeric(10,2)`, **When** the diagram is exported, **Then** the types are written in a form that Mermaid accepts, and the file renders without errors.
7. **Given** a schema with no tables, **When** the user runs `export mermaid`, **Then** no file is written and the user sees a Portuguese message saying there is nothing to export.
8. **Given** an invalid file name (characters other than letters, numbers, `_` and `-`), **When** the user runs `export mermaid <name>`, **Then** nothing is written and a Portuguese error message explains the allowed characters.

---

### User Story 2 - Keep the SQL export working and named consistently (Priority: P1)

As an existing LazyForge user, I want `export` to keep generating the same SQL file as before, and I want both export commands to name their file after my project by default, so I do not have to think about file names.

**Why this priority**: Not breaking released behavior is a hard requirement of the issue, and the shared default name is what makes the two exports predictable.

**Independent Test**: In a project named `loja`, run `export` and `export mermaid` without arguments and confirm the files are `loja.sql` and `loja.mmd`; confirm the `.sql` content is identical to what the previous version produced for the same schema.

**Acceptance Scenarios**:

1. **Given** any schema, **When** the user runs `export`, `export <name>` or `export <name>.sql`, **Then** the generated DDL file and its name are exactly what the previous version produced.
2. **Given** a project named `loja`, **When** the user runs `export` and `export mermaid` without names, **Then** the files share the base name `loja` and differ only by extension.
3. **Given** the user runs `export mermaid` or `export mermaid <name>`, **Then** the diagram is generated (never a DDL file called `mermaid.sql` for the form without extension).
4. **Given** a user who wants a DDL file with the base name `mermaid`, **When** they run `export mermaid.sql`, **Then** a DDL file `mermaid.sql` is generated.

---

### User Story 3 - Find commands faster in a tabbed Help (Priority: P2)

As a user looking for a command, I want the Help panel split into SQL, Export and Info tabs so I find the command I need without reading one long list, and I can see which LazyForge version I am running.

**Why this priority**: Improves discoverability of the new export command and keeps the Help readable, but the export works without it.

**Independent Test**: Open Help, confirm the SQL tab is shown first, switch to Export and Info by click and by keyboard, click a command to copy it to the input, and close with Esc.

**Acceptance Scenarios**:

1. **Given** the editor, **When** the user opens Help, **Then** the panel shows three tab labels (SQL, Export, Info) with SQL active and its commands listed.
2. **Given** the Help is open, **When** the user clicks a tab label, **Then** that tab becomes active and its content is shown.
3. **Given** the Help is open, **When** the user uses the keyboard tab-switch keys, **Then** the active tab changes accordingly, without typing anything in the command input.
4. **Given** the SQL tab, **Then** it lists the same modeling commands the previous Help listed, except the export entries.
5. **Given** the Export tab, **Then** it lists `export [file_name.sql]` (DDL) and `export mermaid [file_name]` (Mermaid ER), each with a short Portuguese description including the output extension.
6. **Given** the Info tab, **Then** it shows "LazyForge v<version>", the LazyForge logo drawn in the terminal and the existing navigation hints.
7. **Given** a command in the SQL or Export tab, **When** the user clicks it, **Then** it is copied to the command input, as before.
8. **Given** the Help is open, **When** the user presses Esc, **Then** the Help closes; if nothing else is open, the existing Esc order continues to apply afterward.

---

### User Story 4 - See the LazyForge identity and version (Priority: P3)

As a user reporting an issue or checking whether I am up to date, I want to see the installed version and the LazyForge logo in the Info tab.

**Why this priority**: Nice-to-have information; it does not affect modeling or export.

**Independent Test**: Open Help, go to Info, and confirm the version text and the logo (an anvil with closed eyes and "z z Z" above it) are shown fully inside the panel.

**Acceptance Scenarios**:

1. **Given** the Info tab, **Then** the version shown equals the published package version.
2. **Given** a narrow terminal where the logo does not fit in the panel, **When** the Info tab is shown, **Then** the logo is not shown in a clipped or broken way and the version text is still shown.

---

### Edge Cases

- A schema with a table that has no columns: the table appears in the diagram without breaking the syntax (valid for Mermaid).
- Table or column names that are not valid Mermaid identifiers: they are converted to valid ones so the file still renders.
- Types with spaces, parentheses, commas or enum options: converted to a single valid token; enum options never break the syntax.
- Column descriptions with quotes or line breaks: written as a safe quoted comment or omitted safely.
- Several FKs between the same two tables and self-referencing FKs: every FK produces its own relationship line.
- A FK whose referenced table does not exist: handled like the existing DDL export treats it; the diagram must still be valid.
- The file already exists: it is overwritten, exactly like the existing DDL export does today.
- `export mermaid` typed with extra spaces or different casing follows the same matching rules as the other export forms.
- Help opened in a very small terminal: content does not overflow the panel and does not bleed into the graph or sidebar behind it.
- Esc with the Help open and a column selection active: Esc first closes the Help (existing overlay-first order).

## Requirements *(mandatory)*

### Functional Requirements

**Mermaid export**

- **FR-001**: The system MUST provide the command `export mermaid [file_name]` that writes a Mermaid `erDiagram` text file with the `.mmd` extension in the current directory.
- **FR-002**: When no file name is given, the base name MUST be the project name chosen when the LazyForge project was created, with no prompt shown to the user.
- **FR-003**: The file name MAY be typed with or without the `.mmd` extension, and MUST accept the same characters as the DDL export file name (letters, numbers, `_` and `-`). Invalid names MUST fail with a Portuguese, actionable message and write nothing.
- **FR-004**: The diagram MUST include every table, every column with its type, PK and FK markers, and one relationship per foreign key.
- **FR-005**: For each foreign key, the referenced (PK) table MUST be the "one" side and the table holding the FK MUST be the "many" side; the relationship label MUST be the FK column name.
- **FR-006**: A column that is both PK and FK MUST be marked with both markers. Self-referencing FKs and multiple FKs between the same two tables MUST all be included.
- **FR-007**: The generated file MUST render without errors in mermaid.live. Table names, column names and types MUST be converted into valid Mermaid tokens; types containing spaces, parentheses or commas MUST become a single valid token; enum options and descriptions MUST NOT break the syntax.
- **FR-008**: The output MUST be deterministic and follow the same table, column and FK order as the schema in the editor.
- **FR-009**: When the schema has no tables, the system MUST NOT write a file and MUST show a Portuguese message saying there is nothing to export.
- **FR-010**: If the target file already exists, the system MUST behave exactly like the existing DDL export (overwrite it).
- **FR-011**: On success the system MUST show a Portuguese message with the full file path; on failure it MUST show a Portuguese message and MUST NOT expose a stack trace.

**Compatibility and naming**

- **FR-012**: `mermaid` MUST be a reserved word of the `export` command: `export mermaid` and `export mermaid <name>` always generate the diagram. `export <name>` and `export <name>.sql` MUST keep generating the DDL file exactly as before for every other name. A user who wants a DDL file with the base name `mermaid` MUST be able to get it with `export mermaid.sql`. This is the only change to the behavior of the existing export and is justified because the issue requires a diagram command inside `export` without a new top-level command.
- **FR-013**: The DDL output, and the file name produced by `export` and `export <name>`, MUST NOT change for any input other than the reserved `mermaid` form.
- **FR-014**: The default file name rule (project name) MUST be the same for both exports, defined in a single place, so that the two exports cannot diverge. Only the extension differs.
- **FR-015**: An explicit name MUST always take precedence over the default and follow the same allowed characters and the same style of error message in both exports.

**Discoverability of commands**

- **FR-016**: `export mermaid [file_name]` MUST appear in the command usage text and the Help, kept consistent with each other, with the command list for each Help tab coming from one place.
- **FR-017**: `README.md` MUST document `export mermaid [file_name]`, the default file name rule and the Help tabs.

**Help panel tabs**

- **FR-020**: The Help panel MUST show three tabs: SQL, Export and Info. SQL MUST be the active tab each time the panel opens.
- **FR-021**: The panel MUST keep its current opaque background, width (up to 70 columns, reduced to fit narrower terminals), close behavior and "click a command to copy it to the input" behavior.
- **FR-022**: The SQL tab MUST list the commands the previous Help listed, except the export entries. The Export tab MUST list only `export [file_name.sql]` and `export mermaid [file_name]`, each with a short Portuguese description including the output extension.
- **FR-023**: The Info tab MUST show "LazyForge v<version>", the LazyForge logo and the existing navigation hints (history, keyboard navigation, mouse).
- **FR-024**: Users MUST be able to switch tabs by clicking a tab label and by keyboard while the Help is open and the command input is not being edited. The keys MUST NOT conflict with existing shortcuts.
- **FR-025**: Esc MUST close the Help first; the existing Esc/`q` order is otherwise unchanged. The BD types panel MUST NOT change.
- **FR-026**: Help content MUST NOT overflow the panel or bleed into the graph or sidebar at small terminal sizes. When the terminal is too short for the tab content, the content area MUST be vertically scrollable.
- **FR-027**: The mouse hint MUST describe only what exists today; the obsolete mention of dragging with the right button MUST be removed.
- **FR-028**: The version shown MUST come from a single constant that must equal the published package version on each release (documented in the plan). This feature MUST NOT change the package version or the changelog.

**Logo**

- **FR-030**: The logo MUST be a static terminal drawing of the LazyForge mascot: an anvil with closed eyes and "z z Z" above it, with amber body, dark eyes and base lines and cyan "z" letters, about 20 columns by 10 rows. It MUST NOT depend on loading an image or on any new dependency.
- **FR-031**: When the panel is too narrow for the logo, the Info tab MUST NOT show a broken or clipped logo and MUST still show the version text.

**Framework upgrade (nocterm 0.9.0)**

- **FR-032**: The `nocterm` dependency constraint MUST be raised from `^0.8.0` to `^0.9.0` (delivered in this same branch and PR; maintainer-approved exception to the "no `pubspec.yaml` change" rule; only the `nocterm` constraint and the resulting lockfile change, never the package version or the changelog).
- **FR-033**: After the upgrade, `dart pub get`, `dart analyze lib` and the existing test suite MUST pass, and nothing else in `lib/` changes because of it. The manual checks (canvas scrolling, column click highlight when feature 004 is present, Help tabs) MUST be repeated in the schema workspace.

### Key Entities

- **Schema**: The tables, columns (name, type, PK flag, enum options, description) and foreign keys modeled by the user; the single source for both exports.
- **Mermaid diagram file**: A text file with the `.mmd` extension that describes the schema as an ER diagram.
- **Project name**: The name chosen when the LazyForge project was created; the default base name of every exported file.
- **Help tab**: One of SQL, Export or Info; has a label and its own content.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: A user can export a Mermaid diagram of a 3-table schema with one command and open it in mermaid.live with zero syntax errors.
- **SC-002**: 100% of exported diagrams for schemas using typical column types (including types with parentheses, commas or spaces) render without errors.
- **SC-003**: For every input that worked before, `export`, `export <name>` and `export <name>.sql` produce a byte-identical DDL file with the same name as the previous version (except the reserved `mermaid` form).
- **SC-004**: Without typing a name, the two exports always produce files with the same base name, the project name.
- **SC-005**: A user finds the export commands in the Help within two clicks (open Help, open Export tab).
- **SC-006**: The Help panel stays fully opaque and without overflow in a terminal of 80 columns by 24 rows.
- **SC-007**: The version shown in the Info tab equals the published package version at release time.
- **SC-008**: With nocterm 0.9.0, the app analyzes cleanly, the existing tests pass (in a temporary copy: 140 passed + 2 workspace tests that need `../dbs_schema_lazyforges`, all passing) and the manual checks show no visual or interaction regression.

## Assumptions

- The existing export overwrites an existing file without asking; the Mermaid export does the same for consistency.
- The Help panel keeps its current width; the logo is sized to fit it.
- Tab-switch keys are defined during planning (decided: `Tab` only; Left/Right keep panning the canvas) and must not clash with existing shortcuts.
- Mermaid ER cardinality is always "one to zero-or-many" (`||--o{`) because the model does not express nullability or unique FKs.
- Mermaid's `erDiagram` has no native enum or description fields, so enum options and descriptions are represented safely as comments or omitted without breaking the syntax.
- The version constant is updated manually on each release together with `pubspec.yaml`; the package version is not bumped by this feature (the issue milestone says v1.0.1 but the published version is 1.0.4, to be confirmed with the maintainer).
- The 0.9.0 upgrade was verified beforehand in temporary copies of `master` and `dev`. Feature 004 relies on the internal `nocterm/src/framework/terminal_canvas.dart` import, which still worked on 0.9.0 but is not a public API.
- Automated tests are not part of this feature; the maintainer will request them at the end.

## Out of Scope

- Exporting to PNG, SVG or PlantUML.
- Changing the DDL export output or its behavior.
- Importing a diagram.
- Previewing a diagram inside the app.
- Exporting only a subset of tables.
- Tabs in the BD types panel.
- Any other change to the editor, the graph, the sidebar or the canvas scrolling.
