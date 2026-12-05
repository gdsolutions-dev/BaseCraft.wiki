Link tables from a SQL Server or Azure SQL database and work on them like local tables.

BaseCraft links SQL Server tables the way Access links ODBC tables. Queries on them run on the server, and the server checks and stores every write. Most behavior is the same as for [PostgreSQL](PostgreSQL); this page covers what is specific to SQL Server.

## Requirements

- **SQL Server 2016 or later**, Azure SQL Database or Azure SQL Managed Instance. BaseCraft refuses an older server.
- **A SQL Server login** (a login name and a password) with `SELECT`, `INSERT`, `UPDATE` and `DELETE` on the linked tables. **Windows authentication and Microsoft Entra ID are not supported.**
- **A primary key** on each table you want to edit. A view or a table without one opens read-only.

Each user enters their own login the first time they connect. The password is never written into the front-end. A remembered password is handled as for PostgreSQL: encrypted with the operating system's protection, tied to the link's encryption mode, and never stored on Linux without a keyring. See [PostgreSQL](PostgreSQL#passwords).

## Link tables

1. Choose **External Data › SQL Server**.
2. Fill in **Server**, **Port**, **Database** and **Encryption**, then click **Connect**.
3. Enter your login in **Server login**.
4. Tick the tables you want and click **Link**.

To copy server tables into local tables instead, use **External Data › Import › SQL Server**.

### Server and named instances

Type a host name and a port (1433 by default), or `host\instance` for a named instance, for example `myserver\SQLEXPRESS`. With an instance name the port is not used: BaseCraft asks the SQL Server Browser service (UDP port 1434) for it. SQL Server Express installs as the named instance `SQLEXPRESS`.

### Encryption

| Option in the dialog | Meaning |
|---|---|
| **Encrypted, certificate checked (recommended)** (default) | The server's certificate must be trusted by the workstation and the host name must match. |
| **Encrypted, trust the server certificate** | Encrypted without checking the certificate. Use it for SQL Server's self-signed certificate. |
| **Not encrypted** | Use only on a trusted network. |

A statement that runs longer than the link's **Query timeout (sec)** (60 by default, 0 for none) is stopped and reported as a timeout. The timeout is measured on the workstation, so a save that times out may have been completed by the server just before. BaseCraft then reports it as a save whose connection was lost and never sends it again by itself.

## Types

| SQL Server | BaseCraft |
|---|---|
| `tinyint`, `smallint`, `int` | Number (Byte, Integer, Long Integer) |
| `IDENTITY` on `smallint`, `int` or `bigint`, the table's only key | AutoNumber. Another identity column keeps its integer type, read-only |
| `bigint` | Number Decimal(19, 0), exact |
| `real`, `float` | Single, Double |
| `decimal(p, s)`, `numeric(p, s)`, p up to 28 | Decimal(p, s) |
| `decimal`, `numeric` with p above 28 | Decimal(28, s), at most 6 decimals, rounded |
| `money`, `smallmoney` | Currency, exact to 4 decimals |
| `bit` | Yes/No (-1 or 0 in expressions, as in Access) |
| `char`, `varchar`, `nchar`, `nvarchar` up to 255 characters | Short Text (n) |
| `varchar(max)`, `nvarchar(max)`, longer text, `text`, `ntext` | Long Text |
| `uniqueidentifier` | Short Text (36) |
| `date`, `smalldatetime`, `datetime`, `datetime2` | Date/Time (fractional seconds not shown) |
| `time` | Date/Time on 1899-12-30 |
| `datetimeoffset` | Short Text (34) |
| Computed columns | Their type, read-only |
| `rowversion` (`timestamp`) | Not a field: BaseCraft uses it to detect conflicts |
| `xml`, `binary`, `varbinary`, `image`, `sql_variant`, `hierarchyid`, `geometry`, `geography`, CLR types | Skipped, listed in the link dialog |

A field is required when its column is `NOT NULL` without a default and is neither an identity nor a computed column. A date before 0100-01-01 reads as Null. A table in the `dbo` schema is linked under its own name; a table of another schema is linked as `<schema>_<table>`. You can rename a link.

## Text comparisons and collations

Access compares text without case and with accents. Most SQL Server collations (`French_CI_AS`, `SQL_Latin1_General_CP1_CI_AS`, `Latin1_General_100_CI_AS`) already do, and BaseCraft compares in the column's own collation, so the server can use indexes.

On a case-sensitive column (`_CS_`, `_BIN`, `_BIN2`), or between two columns with different collations, BaseCraft compares in `Latin1_General_100_CI_AS`. Comparisons, `Like`, `In`, `Between`, `InStr`, `Replace` and joins then ignore case as in Access, and a join between columns of different collations runs without a "collation conflict" error. Such a criterion cannot use the column's index.

## What runs on the server

The closed list of operators, functions, aggregates and query shapes is the same as for PostgreSQL: see [PostgreSQL](PostgreSQL#closed-list-of-functions). BaseCraft translates a query into one T-SQL statement and refuses anything outside the list, with a message that names it.

- Action queries run in one server transaction. An Append that supplies AutoNumber (identity) values is written with `IDENTITY_INSERT`, and the identity continues after the highest value given.
- On a table without a `rowversion` column, an Update query does not check whether another user changed a record between the query's read and its write. A datasheet or form save does check.
- Crosstab queries run on the server. Make-Table queries and `TOP n PERCENT` do not.
- If the connection is lost while an action query runs, whether it completed is unknown: check the table before you run it again.

### Differences from Access

- A division by zero (also `\` and `Mod`) or `Sqr` of a negative number ends the whole query.
- `Nz(v)` without a default gives 0 or an empty text, depending on the type.
- `Space` and `String` with a negative count give Null.
- `DateDiff` with "w" or "ww" and `DatePart` with "ww" are refused.
- A `Like` pattern read from a field is refused (a literal or a parameter works).
- `GROUP BY`, `DISTINCT` and `UNION` follow the column's collation: one group for "Lyon" and "LYON" on a `_CI_AS` column, two on a case-sensitive one.
- `Avg` of a Decimal field is exact on the server, its last decimal truncated rather than rounded.
- In a `Like` class, ranges of ASCII letters or digits (`[a-z]`, `[0-9]`) match those characters only, as in Access. Other ranges follow the collation's order.

## Locking and write conflicts

BaseCraft checks each write against the row as it was read. A conflict opens the **Write Conflict** dialog. A row deleted by another user is reported as deleted. Deletes are not checked: a row is deleted by its key.

- **A table with a `rowversion` column:** the row is updated only if its `rowversion` has not changed. Any change by another user is a conflict.
- **A table without one:** the row is updated only if every field still holds the value read, except Single, Double (`real`, `float`) and Long Text fields. A change in such a field alone is not detected. Dates are compared to the second. Text is compared in the column's collation.

> **Note:** Add a `rowversion` column to tables that several people edit at once. Conflicts are then exact and cheaper to check. Tables made by the [Move to Server wizard](Move-to-Server) get one (`bc_rowversion`).

## Pass-through queries

A pass-through query is written in T-SQL and sent to SQL Server as typed. It works as described in [PostgreSQL](PostgreSQL#pass-through-queries): **Create › Query Design**, then **Query Type › Pass-Through**, SQL view only, with **Connection**, **Returns Records** and **ODBC Timeout** in the Property Sheet. **Connection** offers the servers of your links plus **Other PostgreSQL server…** and **Other SQL Server server…**. Results are a read-only snapshot, **Returns Records = No** is blocked until you **Enable Content**, and a pass-through is never the source of another query.

What differs on SQL Server:

- **One batch.** The text is sent as one batch, with no parameter: declare `@x` in the text. Several statements all run, each in its own transaction unless the text has `BEGIN TRANSACTION … COMMIT`.
- **No `GO`.** `GO` is a separator of SQL Server's tools, not T-SQL; the server refuses it.
- **Each run has its own connection.** A `SET`, a `#temp` table or an open transaction never reaches your linked tables or the next run.
- **Which result.** The records are the first result set; later ones are ignored. The row count adds up every statement's rows (`SET NOCOUNT ON` hides them).
- **Types.** Common types map as in the table above. Any other type (`xml`, binary as `0x…`, `sql_variant`, `hierarchyid`, spatial) shows as Long Text.
- **Values.** A date is the server's own date and time, never shifted to the workstation's zone. A `datetimeoffset` shows in UTC; use `CONVERT(nvarchar(34), x)` in the text to see its own offset. A `decimal` or `money` value is read as a double (about 15 significant digits); use `CAST(x AS varchar(48))` when every digit matters.

## Known limitations

- The average of a Decimal *expression* (such as `Avg([Amount] * 2)`) is computed as a Double.
- `Round`, `CInt`, `CLng`, `CCur`, `\` and `Mod` work on `decimal(38, 10)`: a value above 10^28 ends the query with an overflow, and `Round(x, n)` keeps at most 6 decimals.
- Currency above about 9 × 10^11 shows its last decimal rounded.
- A `bigint` identity above 2^53 shows rounded; the row is still found by its exact value.
- Temporal tables: the period columns are read-only.
- An `INSTEAD OF` trigger that writes nothing: on a table with a `rowversion` column BaseCraft notices and refuses the save. Without one it cannot tell, and the save looks successful. Refresh to see the stored data.
- A `varchar` primary key holding a character outside the database's code page is not found again after a save. Prefer `nvarchar` keys.
- **Stop** does not interrupt Refresh Link, the link dialog's table list, exports from a server table or saves.

## See also

[PostgreSQL](PostgreSQL) · [Move to Server](Move-to-Server) · [Linked Tables](Linked-Tables) · [Queries](Queries) · [Troubleshooting](Troubleshooting)
