BaseCraft can import a Microsoft Access database (`.mdb` or `.accdb`) into a BaseCraft database: tables with their data, relationships, queries, forms, reports, macros and VBA code (converted to Python).

> **Note:** Importing needs no copy of Microsoft Access. BaseCraft reads everything from the file itself, on Windows, macOS and Linux. On a Windows PC that has Microsoft Access, you can optionally let Access read the structure.

## What is imported

| From the Access file | In BaseCraft |
|---|---|
| Tables and their rows | Tables with their data. Keys, indexes and field rules (default values, validation rules, captions, lookup lists) are read too. |
| Relationships | Relationships. One that cannot enforce referential integrity (some rows have no matching row) is created without it, and the report says so. |
| Linked tables | Optionally relinked to their Access file, read-only (see below). |
| Queries | Queries. A query that BaseCraft's SQL does not read is kept as SQL text and listed in the report. |
| Forms and reports | Forms and reports with their controls, positions, sizes and data sources. A control with no equivalent is replaced by a label. The report lists what was left out. |
| Macros | Macros, with their actions. An action without an equivalent is kept as a comment. |
| VBA modules, class modules and the code behind forms and reports | Python modules (see [Python](Python)). Lines that cannot be translated with certainty are kept as `# TODO VBA` comments. |

Nothing of the database runs during the import. The Access file is never changed.

## What is not imported

- **Protected VBA projects.** A VBA project protected by a password is not read. The report says so ("the VBA project is protected by a password"). A compiled file (ACCDE or MDE) has no VBA source: the report says so too.
- **Unsupported column types.** A column of a type BaseCraft does not read is skipped, and the report names it.
- **Linked tables** are not imported as data. They are relinked or skipped (see below).
- **Access 97 files**, read from the file alone, give no keys, indexes or field rules. For those, use an export folder or Microsoft Access (see "Where the structure comes from").

## Import a database

1. Open the database that will receive the data (or create a new one).
2. Click **External Data** › **Import & Link** › **Access**.
3. Choose the `.mdb` or `.accdb` file.
4. In the **Import from Access** dialog:
   - In the **Tables** list, tick the tables to import (**Select All** ticks them all).
   - Choose where the structure comes from (see the next section).
   - Tick or untick **Import the queries**, **Forms and reports** and **Macros and modules**. All are ticked by default.
   - If the file has linked tables, tick or untick **Relink the linked tables (n)**.
5. Confirm the dialog. For a large file, BaseCraft warns that the import may take a while.
6. When the import ends, the import report opens.

If you untick queries, forms and reports, or macros, the report says those objects were not imported.

> **Note:** The import button is unavailable when the open database is read-only.

## Where the structure comes from

The **Structure** group of the dialog has up to three choices:

- **Read the exact structure with Access** (only on Windows with Microsoft Access installed). Access opens a copy of the file, out of sight. Nothing of the database runs, and the file is not changed. Tick **Keep the export folder** to keep what Access wrote: a folder with the structure of the tables, the SQL text of the queries, and the forms, reports, macros and VBA modules as text (no rows, no database password). You can use it later on any computer.
- **Use an export folder…**: use a folder kept by a previous import (or made on a PC with Access). Choose **Choose another folder…** to pick a different one. A folder that is incomplete, not an export, or made from another file is refused.
- **File only**: everything is read from the file itself. This is the only choice on macOS and Linux, and on Windows without Access.

Reading from the file alone gives the tables and their data, keys, indexes, field rules, forms, reports, macros and modules. A file saved in the Access 97 format is the exception: it gives no keys, indexes or field rules that way.

## Linked tables

An Access front-end holds linked tables that point to another Access file. With **Relink the linked tables (n)** ticked, BaseCraft turns them into links to their Access file. They stay in that file and are read-only in BaseCraft.

A linked table is not relinked when:

- its source is not an Access file;
- its Access file is not found;
- the file no longer holds that table, or cannot be read;
- it points to the file being imported.

The report says which. See [Linked Tables](Linked-Tables) for what a linked table can do.

## VBA converted to Python

BaseCraft translates VBA into Python at import: standard modules, class modules, and the code behind forms and reports. Event procedures (`cmdOk_Click`, `Form_Open`...) are wired as `[Event Procedure]` on the form, report or control.

- Each converted module keeps the original VBA text, hidden. Nothing is lost.
- A line that cannot be translated with certainty is written as a comment: `# TODO VBA (line n, reason): <VBA line>`. Search the module for `TODO VBA` to finish by hand.
- The import report gives the number of TODO lines per module, for example "Module "Utils": VBA converted to Python (120 lines, 3 to finish by hand, marked TODO)".

The reasons, and everything that is converted, are listed on the [Python](Python#vba-converted-from-access) page.

## Enable Content after an import

Macros, modules and event code that come with an import are received, not written by you. Unless the database sits in a trusted folder, the security bar appears when the import ends, and nothing of it runs until you click **Enable Content**. See [Security and Trusted Folders](Security-and-Trusted-Folders).

## The import report

When the import ends, **Import report: <file>** opens. It lists every object in three groups:

- **Imported as it was**
- **Imported with a difference**
- **Not imported**

For each line, it gives the object and the reason: for example a validation rule BaseCraft cannot keep, a query kept as SQL text, a control replaced by a label, a macro action kept as a comment, a table linked or not relinked.

Click **Save the report** to write it to a text file (named `Import report <file>.txt`) so you can work through it later.

## Tips

- Import into a new, empty database first, check the report, then decide what to fix.
- Work through the `TODO VBA` comments with the original VBA in front of you. Python in BaseCraft cannot read your disk, start programs or reach the network, so code that does so has to be redesigned (see [Python](Python#what-python-cannot-do)).
- Some event expressions and event procedures of forms and reports are not converted: the event is left empty, and the report lists each one.

See also: [Python](Python), [Macros and Events](Macros-and-Events), [Linked Tables](Linked-Tables), [Import and Export](Import-and-Export), [Security and Trusted Folders](Security-and-Trusted-Folders), [Getting Started](Getting-Started).
