# Quickstart: validating Mermaid export and tabbed Help

Run only from `../dbs_schema_lazyforges` (never from the clone):

```bash
cd ../dbs_schema_lazyforges
dart --enable-vm-service ../lazy_forges/bin/lazy_forge.dart
```

1. Create 3 tables with PK and FK, run `export mermaid`, open the `.mmd` in mermaid.live: tables, columns, `PK`/`FK`, relationships (`||--o{`).
2. Run `export`: the `.sql` is unchanged. Run `export mermaid.sql`: a DDL file named `mermaid.sql`.
3. In a project named `loja`: `export` -> `loja.sql`, `export mermaid` -> `loja.mmd`; with an explicit name the explicit name wins.
4. Open Help: check the SQL, Export and Info tabs (click and Tab), the version and the logo, Esc closing, copying a command by click; repeat in a small terminal (80x24).
5. With nocterm 0.9.0: check canvas scrolling and the Help panel opacity.

In the repository (static checks only): `dart pub get`, `dart analyze lib`, `dart test tests`.
