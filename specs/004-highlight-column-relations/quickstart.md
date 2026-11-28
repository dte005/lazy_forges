# Quickstart: validating the column highlight

Prerequisites: `dart pub get` in the repository; run the app only from `../dbs_schema_lazyforges` (never from the clone).

```bash
dart analyze
cd ../dbs_schema_lazyforges
dart --enable-vm-service ../lazy_forges/bin/lazy_forge.dart
```

Open a project with several tables and crossing relationships, then follow "How to Validate Manually" in [spec.md](spec.md):

1. Click an FK row: only its line turns heavy, bold, in front, same color.
2. Click a referenced PK: all lines pointing to it are heavy.
3. Click another column, then the same one: selection moves, then clears.
4. Scroll both axes with a selection: highlight stays; clicks hit the column under the pointer (check with horizontal scroll > 0).
5. Open Help, press Esc twice (overlay closes, then selection clears), then Esc again (editor leaves).
6. Remove the selected column or table with a command: highlight disappears.

Optional automated check (only if the maintainer asks): in-process nocterm test with a built `SchemaState` and a temp directory; never start the app inside the clone.
