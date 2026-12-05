Link tables from a PostgreSQL server, work on them like local tables, and send your own SQL with pass-through queries.

BaseCraft links PostgreSQL tables the way Access links ODBC tables. The links appear in the Navigation Pane. Datasheets, forms and queries on them run on the server, and the server checks and stores every write. When two people change the same record, the second save shows the **Write Conflict** dialog.

## Requirements

- **PostgreSQL 14 or later.** BaseCraft refuses an older server.
- **A login** with `SELECT`, `INSERT`, `UPDATE` and `DELETE` on the linked tables, plus `USAGE` on their schemas. BaseCraft lists only the tables this login can read.
- **A primary key** on each table you want to edit. A view or a table without one opens read-only.

## Link tables

1. Choose **External Data › PostgreSQL** (the Link command, not Import).
2. Fill in **Server**, **Port**, **Database** and **Encryption**, then click **Connect**.
3. Enter your user name and password in **Server login**.
4. Tick the tables you want and click **Link**.

Tables without a primary key show "no primary key: read-only". Columns BaseCraft cannot read are listed as "columns not linked".

To copy server tables into local tables instead (no link), use **External Data › Import › PostgreSQL**. See [Move to Server](Move-to-Server#import-from-a-server).

### Encryption modes

| Option in the dialog | Meaning |
|---|---|
| **Encrypted, certificate checked (recommended)** (default) | The server's certificate must be trusted by the workstation (install its authority's certificate in the system store) and the host name must match. |
| **Encrypted, certificate not checked** | Encrypted, but the certificate is not verified. |
| **Not encrypted** | Use only on a trusted network. |

### Passwords

Each user logs in with their own PostgreSQL login. The password is never written into the front-end.

If you tick **Remember the password on this workstation** (ticked by default), the password is encrypted with the operating system's protection (DPAPI on Windows, the desktop keyring on Linux) and stored in `credentials.json` in BaseCraft's user data folder. A remembered password belongs to the link's encryption mode: if you change the mode, it is asked once more.

> **Note:** On Linux without a keyring (no GNOME Keyring or KWallet), BaseCraft never stores the password in a weaker form. **Remember the password** is disabled and the password is asked at each session.

### Timeout

The link's **Query timeout (sec)** is 60 by default; 0 means none. A longer statement is stopped and reported as a timeout. Change it in the [Linked Table Manager](Linked-Tables).

## Types

| PostgreSQL | BaseCraft |
|---|---|
| `int2`, `int4` | Number (Integer, Long Integer) |
| `serial` or identity | AutoNumber |
| `int8` | Number Decimal(19, 0), exact |
| `float4`, `float8` | Single, Double |
| `numeric(p, s)`, p up to 28 | Decimal(p, s) |
| `numeric` without precision, or p above 28 | Decimal(28, 6), rounded to 6 places |
| `bool` | Yes/No |
| `varchar(n)`, `char(n)`, n up to 255 | Short Text (n) |
| `text`, longer `varchar`, `citext`, enums, `json`, `jsonb` | Long Text |
| `uuid` | Short Text (36) |
| `date`, `timestamp` | Date/Time (fractional seconds not shown) |
| `timestamptz` | Date/Time, wall clock in the workstation's time zone |
| `time` | Date/Time on 1899-12-30, as in Access |
| `money`, `interval`, `bytea`, arrays, geometry, ranges, `xml`, others | Skipped, listed in the link dialog |

A date outside 0100-01-01 to 9999-12-31, `infinity` or a BC date reads as Null.

## What runs on the server

BaseCraft translates a query on linked tables into one PostgreSQL statement and sends every value as a parameter.

- **Select queries** on one or several joined server tables, including data entry through a query on several tables (one server transaction, all or nothing).
- **Action queries** (Append, Update, Delete) run on the server in one transaction. **Crosstab queries** run there too.
- **Make-Table queries** do not run on a server source. Create the table on the server, then fill it with an Append query.
- A query cannot mix local tables and server tables.
- `TOP n PERCENT` is refused.

### Closed list of functions

Anything outside the list is refused before a statement is sent, with a message that names the function.

- **Operators:** `=` `<>` `<` `<=` `>` `>=` (text compared without case, accents kept), `&`, `+` `-` `*` `/` `^` `\` `Mod`, `And` `Or` `Not` `Xor`, `Like`, `Between`, `In`, `Is Null`, subqueries.
- **Functions:** `IIf`, `Nz`, `IsNull`, `CBool`, `Len`, `Left`, `Right`, `Mid`, `Trim`, `LTrim`, `RTrim`, `UCase`, `LCase`, `InStr`, `Replace`, `Space`, `String`, `Round`, `Int`, `Fix`, `Abs`, `Sgn`, `Sqr`, `CInt`, `CLng`, `CDbl`, `CCur`, `Date`, `Time`, `Now`, `Year`, `Month`, `Day`, `Hour`, `Minute`, `Second`, `Weekday`, `DateAdd`, `DateDiff`, `DatePart`, `DateSerial`, `TimeSerial`.
- **Aggregates:** `Count`, `Sum`, `Avg`, `Min`, `Max`, `StDev`, `StDevP`, `Var`, `VarP`.
- **Refused:** `Format`, `Val`, `CStr`, `Str`, `CDate`, `IsNumeric`, `IsDate`, `StrComp` (they depend on regional settings), `First`, `Last`.

A query that uses a refused function stays usable on local tables only. To use any server function, write a [pass-through query](#pass-through-queries).

### Action queries

A row that one of BaseCraft's rules refuses is counted by cause and skipped only if you choose to run the query anyway. A row the server itself refuses (a duplicate key, a missing parent record) cancels the whole query: nothing is written. If the connection is lost while the query runs, whether it completed is unknown: check the table before you run it again.

## Differences from Access

- Text comparisons ignore case. On a server whose `LC_CTYPE` is `C`, accented capitals such as `É` are not folded: there, "ÉTÉ" and "été" differ. A server created with a UTF-8 locale or an ICU collation folds them.
- A division by zero, or `Sqr` of a negative number, ends the whole query (Access gives an error in that cell only).
- `Replace` is case-sensitive.
- `GROUP BY`, `DISTINCT` and `UNION` group text case-sensitively ("Lyon" and "LYON" are two groups).
- A date with fractional seconds is truncated to the second.
- `Nz(v)` without a default gives 0 or an empty text, depending on the type.
- A `Like` pattern read from a field is refused (a literal or a parameter works).
- `DateDiff` with "w" or "ww" and `DatePart` with "ww" are refused.
- Text comparisons use `lower()`, so the server does not use an index on that column for them.

## Pass-through queries

A pass-through query is written in PostgreSQL's own SQL and sent to the server exactly as typed. BaseCraft never reads or rewrites it, so any server function works (`string_agg`, window functions, `generate_series`, your own functions).

### Create one

1. Choose **Create › Query Design**.
2. Choose **Query Type › Pass-Through**. The query opens in SQL view only.
3. In the Property Sheet, set **Connection** to one of the servers of your links, or to **Other PostgreSQL server…** for another server.
4. Type the SQL text.

### Properties

- **Connection:** one entry per host, port, database, encryption mode and user. The query keeps the connection, not the password. No linked table is needed.
- **Returns Records:** Yes for a query that returns rows (`SELECT`, or `INSERT … RETURNING`), No for one that only acts (`UPDATE`, `DELETE`, a function call).
- **ODBC Timeout:** seconds the server may take, from 0 to 3600. 0 means no limit; the default is 60.

### What is sent

- The text goes through PostgreSQL's simple query protocol. Several statements separated by `;` all run, as one implicit transaction unless the text has its own `BEGIN` and `COMMIT`.
- No parameter is bound: `[City ?]` or `$1` are refused by the server.
- Each run opens its own connection and closes it afterwards. A `SET`, a `BEGIN` without `COMMIT` or a temporary table never reaches your linked tables or the next run.

### Results

A query that returns records shows as a **read-only datasheet** and can be the record source of a form or a report. BaseCraft holds the whole result in memory, and sorts, filters and counts it there.

- The text runs again when you open the query, form or report, and on Requery (Shift+F9). It does not run again when you scroll, sort or filter.
- An export writes the result the window already holds.
- Put the filter or the grouping in the SQL, and do not return millions of rows.
- Types not in the type table above (`money`, `interval`, arrays, `bytea`, enums, `citext`) show as Long Text, in the server's text form.
- A column BaseCraft cannot name (empty, repeated, such as two `?column?`) is called `Expr1000`, `Expr1001`… Give columns an alias (`AS "Total"`) to choose their names.

### Returns Records = No

The query runs at once, with no confirmation, from the Navigation Pane, Design view's Run or a macro's OpenQuery. It also runs on a read-only front-end and in runtime mode, because it changes the server, not the file. Open datasheets read their data again afterwards.

### Security and trust

- A pass-through with **Returns Records = No** is an action. It is blocked while content is disabled and runs after **Enable Content** or from a trusted folder. See [Security and Trusted Folders](Security-and-Trusted-Folders).
- A pass-through with **Returns Records = Yes** is **not** blocked: it opens in disabled mode, and so does a form or report built on it. Such a query can still write on the server (`UPDATE … RETURNING`, a function with side effects). Give people who open files you do not trust a login with only the rights they need. The server decides what a query may change; BaseCraft's validation rules and relationships do not apply.
- **A remembered password needs a trusted file.** In a file you have not trusted, a pass-through asks for the password even if it was remembered. A file with no active content at all counts as not trusted. The login prompt then says so. Linked tables keep using the remembered password.
- Every pass-through definition is part of the content that **Enable Content** approves. A copy of an approved file with a pass-through added or changed is not approved: its content is disabled again.

### Limits

- A pass-through is **never the source of another query**, of a lookup's Row Source, or of a combo box or list box. Put the filter or grouping in its own text.
- **Show Table** does not list pass-throughs.
- The Linked Table Manager does not relink pass-throughs. After a server moves, choose the connection again in each pass-through's Property Sheet.
- **Stop** cancels the statement on the server and BaseCraft stays usable. If the connection is lost during a run, BaseCraft says it does not know whether the text ran and never sends it again by itself.
- A timeout names the **ODBC Timeout** property.

## Known limitations

- **A save that loses its connection.** BaseCraft cannot know whether the server stored the record. It says so, keeps the record as typed and never resends it by itself. In a datasheet, choose **Home › Refresh** to see whether it was stored, then press Esc to drop your copy or **Save Record** to send it again. In a form, Refresh saves the record first, so the message appears again: press Esc or **Save Record**.
- **Stop does not interrupt every call.** Refresh Link, the link dialog's table list, exports from a server table and saves cannot be stopped with Stop.
- **Pass-through results stay in memory** until the query is saved, renamed or deleted, or the database closes.
- **A front-end on a shared folder.** A file that holds only PostgreSQL links, opened from a share, needs the **Front-end application** option ticked in **File › Options › Current Database** so a runtime copy can be made. Tick it before you distribute the file.

## Design view of a linked table

A linked table's Design view keeps the server's structure (names, types, sizes, required) locked. BaseCraft's own properties (caption, description, format, input mask, default value, validation rule and text, Lookup, Indexed, the table's description and rule) can be edited. They are saved in the front-end, never on the server, together with the datasheet column widths.

## See also

[SQL Server](SQL-Server) · [Move to Server](Move-to-Server) · [Linked Tables](Linked-Tables) · [Queries](Queries) · [Split Database](Split-Database) · [Troubleshooting](Troubleshooting)
