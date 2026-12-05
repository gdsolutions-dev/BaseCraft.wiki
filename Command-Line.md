`basecraft-cli` creates and inspects BaseCraft databases from a terminal or a script, without opening the application. It is meant for automation: generating a database from a JSON description, listing what a database holds, or extracting attachments.

> **Note:** `basecraft-cli` is built from the BaseCraft source with `npm run build:cli`. It works on `.basecraft` files only.

## Usage

```
basecraft-cli --version
basecraft-cli new FILE
basecraft-cli script SPEC.json FILE
basecraft-cli resources FILE
basecraft-cli charts FILE
basecraft-cli attachments FILE TABLE FIELD [ROWID [--extract DIR]]
basecraft-cli commands
basecraft-cli describe ID
```

`FILE` must end in `.basecraft`. Run with a wrong or missing argument, the program prints the usage line.

**Exit codes:** `0` success, `1` the operation was refused (the message is printed on the error output), `2` usage error.

## Commands

| Command | What it does | Example |
|---|---|---|
| `--version` | Prints the version, as `basecraft-cli <version>`. | `basecraft-cli --version` |
| `new FILE` | Creates a new, empty BaseCraft database. Refused when the file already exists. | `basecraft-cli new sales.basecraft` |
| `script SPEC.json FILE` | Applies a list of operations from a JSON file to an existing database (see below). | `basecraft-cli script spec.json sales.basecraft` |
| `resources FILE` | Lists the shared images of the database as JSON (name, type, size in bytes). | `basecraft-cli resources sales.basecraft` |
| `charts FILE` | Lists the charts of the database as JSON: the object (kind and name), the control, the chart type and the source. | `basecraft-cli charts sales.basecraft` |
| `attachments FILE TABLE FIELD [ROWID [--extract DIR]]` | Lists the files held in an Attachment field as JSON, for every row or for one row. With `--extract DIR`, writes the files to the folder `DIR` (created if needed; an existing file is never overwritten). | `basecraft-cli attachments sales.basecraft Products Photos 12 --extract out` |
| `commands` | Prints the list of script operations, with their parameters, as JSON. | `basecraft-cli commands` |
| `describe ID` | Prints one script operation (for example `table.create`) in full. | `basecraft-cli describe rows.insert` |

## Scripts

A script is a JSON file holding an array of operations. Each operation is an object with an `"op"` and its parameters:

```json
[
  { "op": "table.create", "name": "Customers",
    "fields": [
      { "name": "ID", "type": "autoNumber" },
      { "name": "Name", "type": "shortText" }
    ] },
  { "op": "rows.insert", "table": "Customers",
    "rows": [ { "Name": "Ada" }, { "Name": "Grace" } ] },
  { "op": "query.create", "name": "ByName",
    "sql": "SELECT * FROM Customers ORDER BY Name" }
]
```

```
basecraft-cli new sales.basecraft
basecraft-cli script spec.json sales.basecraft
```

How scripts run:

- **All or nothing.** The operations run on a temporary copy of the database. The copy replaces your file only if every operation succeeded. On a failure, the message names the operation (`op #1 rows.insert: ...`) and your file is untouched.
- **The database must be closed.** The program takes the database's lock. If someone has it open, it refuses and tells you who.
- **Current format only.** The file must be at the format of this version of the program. An older file must be opened once in BaseCraft to be upgraded first.
- **Active content.** A script that creates a macro or a Python module gives the database active content. The program never enables it: BaseCraft asks you to enable it when the file is opened. The program tells you so when it finishes.
- **Python is not run.** The program has no Python engine. Python source in a module is stored as written and is not checked; BaseCraft shows a syntax error when the module is opened.

### Operations

| Operation | What it does |
|---|---|
| `table.create` | Creates a table with its fields (`name`, `description`, `fields`). A field has a `name`, a `type` (`autoNumber`, `shortText`, `longText`, `number`, `currency`, `dateTime`, `yesNo`, `hyperlink`, `attachment`) and the usual field properties. Refused when the name is invalid or taken, or a field is invalid. |
| `relation.create` | Creates a relationship (`parentTable`, `parentFields`, `childTable`, `childFields`, and optionally `name`, `enforce`, `cascadeUpdate`, `cascadeDelete`, `joinType`). Both tables must already exist. Referential integrity is enforced by default. The relationship does not appear in the Relationships window until you click **All Relationships** there. |
| `query.create` | Creates a saved select or union query from SQL (`name`, `sql`). Action queries and crosstab queries are refused, as are queries over missing tables. |
| `form.create` | Creates a form. `layout` is `auto` (an instant form for a `recordSource`) or `doc` (a full design document in `doc`). Event properties take a macro name, `Macro.Sub` or an embedded macro, or a Python call `=Name(...)` whose function exists in exactly one module. The macro or module must be created earlier in the same script. Chart controls are accepted in `doc` forms. |
| `report.create` | Creates a report, with the same `layout` choices as `form.create` (`auto` is a tabular report; `lang` sets the language of its texts, default `en`). |
| `rows.insert` | Inserts rows into a local table (`table`, `rows`). The same checks as when you save a record apply: conversions, default values, Required, validation rules, unique indexes and enforced relationships. Text values are read in the canonical locale: numbers as `1234.5`, dates as `2026-01-31` or `2026-01-31 14:30`. It stops with the row and field at the first row the application would refuse. Linked tables are refused. |
| `macro.create` | Creates a macro from its items (actions, comments, groups, If blocks and submacros). Unknown actions are refused. See [Macros and Events](Macros-and-Events). |
| `module.create` | Creates a Python module (`name`, `code`). The name must be a valid Python name, not a keyword, and not used by another module. See [Python](Python). |
| `resource.add` | Adds a PNG, JPEG, GIF or WebP image (1 MB at most, checked by its content) from a file path to the shared image gallery. The name defaults to the file name without extension. A form or report then draws it with `{ "PictureType": "shared", "Picture": "<name>" }`. See [Images](Images). |

Run `basecraft-cli describe <operation>` for the exact parameters of each one.

## Tips

- Create the tables first, then relationships, queries, forms and reports that use them.
- Create a macro or module before the form or report that calls it.
- To check what a script produced, open the database in BaseCraft, or use `charts`, `resources` and `attachments` to list its content.

See also: [Getting Started](Getting-Started), [Tables](Tables), [Macros and Events](Macros-and-Events), [Python](Python), [Images](Images), [Charts](Charts).
