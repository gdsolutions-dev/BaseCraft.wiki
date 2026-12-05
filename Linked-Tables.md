A linked table shows data that stays in another file or on a server. You use it like any other table, in datasheets, queries, forms and reports, but the data is not copied into your database.

## What you can link

| Source | Button (External Data › Import & Link) | Notes |
|---|---|---|
| Another BaseCraft file or a SQLite file | **BaseCraft or SQLite Database** | Editable, unless the source is read-only (see "State" below). |
| An Access database (`.accdb`, `.mdb`, password-protected ones too) | **Link Access Database** | Read-only. Refreshed when the file changes. |
| A text file (CSV, delimited, fixed width) | **Text File** | Read-only. See below. |
| An Excel sheet (`.xlsx`, `.xlsm`) | **Excel** | Read-only. See below. |
| A PostgreSQL server | **PostgreSQL** | See [PostgreSQL](PostgreSQL). |
| A SQL Server database | **SQL Server** | See [SQL Server](SQL-Server). |

Linked tables appear in the Navigation Pane among the tables. A linked table's name must not already be used in your database.

## Link tables from a BaseCraft, SQLite or Access file

1. Click **External Data** › **Import & Link** and choose **BaseCraft or SQLite Database** or **Link Access Database**.
2. Pick the file. The file filters offer BaseCraft databases, SQLite files or Access databases. If an Access file is protected, a **Database Password** box asks for the password.
3. In the **Link Tables** box, tick the tables to link (**Select All** ticks them all).
4. Click **Link**.

A database cannot be linked to itself. If a table is of a kind BaseCraft cannot link, the box says so ("Table not supported"). Columns of a type BaseCraft does not read (attachment, OLE object, multivalued field, binary, Date/Time Extended) are not linked, and the box lists them.

## Link a text file or an Excel sheet

BaseCraft links a text file or an Excel sheet the way Access does. Use it for a price list or an export from another program, refreshed by dropping a new file in the same place.

1. Click **External Data** › **Import & Link** and choose **Text File** or **Excel**.
2. Pick the file. For Excel, pick the sheet.
3. Under **Destination**, choose **Link to the data source by creating a linked table** instead of the import choices.
4. Go through the wizard: the same steps as an import, without the primary key step. Each field keeps its name and type and can be skipped. A skipped field is not part of the link. A field cannot be indexed.
5. Name the table. The wizard proposes the file name without its extension (text) or the sheet name (Excel).

One linked table per sheet: link a workbook twice to use two of its sheets. The file cannot be the database that is open.

### Read-only

Both links are read-only, as in Access. A change typed in a datasheet or sent by a query is refused. BaseCraft never writes to the file, and never creates a lock file or any other file beside it.

### Refreshed when the file changes

The file is read when the link is used. When its size or modification time changes, the next read shows the new content, without a refresh. If the file is gone, the Linked Table Manager shows **File not found**, and the link reads again when the file is back. **Refresh Link** rebuilds the copy at once.

A file bigger than 100 MiB is not linked. A text file over that limit can still be imported (up to 2 GiB).

### The link keeps its settings

The settings you chose in the wizard are stored in the link: delimiter, qualifier, header row, encoding, date order, decimal and thousands separators, and each field's name and type. BaseCraft never guesses them again from the file. An encoding left on automatic is resolved once, when you link.

- A value that does not fit its field's type reads as empty (Null). A short text longer than its field's size is cut.
- **With a header row, columns are matched by name.** Inserting or reordering columns in the file does not move values between fields. A column renamed in the file reads as empty in its field, and a new column is ignored.
- **Without a header row, columns are matched by position.** The file is trusted to keep its column order.
- A missing column reads as empty.
- For Excel, a sheet that is no longer in the workbook shows **Table missing from the source**.

### Not supported for text and Excel links

- Writing to the file.
- Excel `.xls` files (only `.xlsx` and `.xlsm`), named ranges, and a range inside a sheet.
- A primary key, indexes or enforced relationships on the link.
- Saved link specifications.
- The generic link dialogs do not list these files: use the **Text File** and **Excel** wizards.

## Linked Table Manager

Click **External Data** › **Import & Link** › **Linked Table Manager** (or right-click a linked table and choose **Linked Table Manager**) to see all links and their state.

The list has the columns **Table**, **Type**, **Source** and **State**. The **Type** is one of: BaseCraft database, SQLite file, Access database, PostgreSQL server, SQL Server server, ODBC database, Text file, Excel workbook. The **State** is one of:

| State | Meaning |
|---|---|
| OK | The link works. |
| Read-only | The source is read-only, for example because another user has it open ("opened by user on host"), or it sits in a synchronized folder. |
| Abandoned lock | A lock left by a program that crashed: refresh to take it over. |
| File not found | The source file is not where the link says. |
| Table missing from the source | The file no longer holds that table. |
| File cannot be read | The file is damaged or not a database. |
| Password required | A protected Access file needs its password. |
| Earlier version of BaseCraft / Newer version of BaseCraft | The source was written by another BaseCraft version. |
| Source not supported | BaseCraft cannot link this source. |

Server links add states such as **Login required**, **Server unreachable** and **Certificate not trusted**: see [PostgreSQL](PostgreSQL) and [SQL Server](SQL-Server).

The box has these buttons:

- **Refresh**: reads the sources again and rebuilds the link.
- **Change Source…**: moves a link to another file when the original moved. For a text or Excel link the new file must be of the same kind and keeps the settings. An Excel target must be a workbook that holds every linked sheet. A text target is refused when it is a database or a workbook.
- **Close**.

## Other commands on a linked table

Right-click a linked table in the Navigation Pane:

- **Refresh Link** reads the source again.
- **Convert to Local Table** copies the current content into a local table, which can then be edited. BaseCraft asks you to confirm: the data is copied into this database and the link is removed.
- Deleting a linked table deletes only the link. The table stays in its source file.

Opening a linked table in Design view shows a warning, as in Access: its structure belongs to its source file and cannot be modified here. You can open it anyway, read-only.

Cut, Copy and Paste are not available on a linked table.

## Linked tables and Access import

When you import an Access front-end, its own linked tables can be relinked to their Access file. See [Importing from Access](Importing-from-Access).

## Linked tables and split databases

A front-end made by **Split Database** links to a shared data file. See [Split Database](Split-Database).

> **Note:** A front-end that holds text or Excel links opens in an older BaseCraft with those links reported as unsupported. Nothing is rewritten.

See also: [PostgreSQL](PostgreSQL), [SQL Server](SQL-Server), [Split Database](Split-Database), [Move to Server](Move-to-Server), [Import and Export](Import-and-Export), [Importing from Access](Importing-from-Access), [Tables](Tables).
