# delsafe-sqlite

Safe, idiomatic **SQLite3** database driver and prepared-statement bindings for **DelSafe** (`libsqlite3` via C FFI).

## Requirements

- `sqlite3` system library (already pre-installed on most Linux/macOS systems, via MSYS2 `mingw-w64-ucrt-x86_64-sqlite3`, or `delsafec pkg add-sys sqlite3`).

## Installation

```bash
delsafec pkg add delsafe-sqlite
```

## Quick Example

```delsafe
module app;

import delsafe_sqlite;

program Main;
var
    db: Database;
    stmt: Statement;
begin
    db := OpenMemory().value;
    Exec(borrow db, borrow "CREATE TABLE items (id INTEGER PRIMARY KEY, name TEXT);");

    stmt := Prepare(borrow db, borrow "INSERT INTO items (id, name) VALUES (?1, ?2);").value;
    BindInt(borrow db, borrow stmt, 1, 1 as Int64);
    BindText(borrow db, borrow stmt, 2, borrow "DelSafe");
    Step(borrow db, borrow stmt);
    Finalize(mut borrow stmt);

    let name := QueryScalarText(borrow db, borrow "SELECT name FROM items WHERE id = 1;").value;
    if name.is_some then
        PrintLn("Loaded: %s", name.value);
    end if;

    Close(mut borrow db);
end app.
```

## Testing

```bash
delsafec test --target=all
```
