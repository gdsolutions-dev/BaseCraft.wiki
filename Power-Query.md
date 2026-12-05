Read the tables of a `.basecraft` file in Excel or Power BI through Power Query.

A `.basecraft` file is an ordinary SQLite database, so Excel and Power BI can read its tables through an ODBC driver. Power Query has no built-in SQLite connector.

## Connect

1. Install a SQLite ODBC driver, for example the [SQLite ODBC Driver](http://www.ch-werner.de/sqliteodbc/). Use the same bitness (32 or 64 bit) as Excel or Power BI.
2. In Power Query, open the **Advanced Editor** and enter:

```m
let
    // Path of the SQLite file
    Path = "C:\Data\file.basecraft",

    // Connection string (driver name exactly as listed in the ODBC administrator)
    Connection = "Driver={SQLite3 ODBC Driver};Database=" & Path & ";",

    // Source: navigator of tables and views
    Source = Odbc.DataSource(Connection, [HierarchicalNavigation = true])
in
    Source
```

3. Pick the tables or views you want in the navigator.

## Tips

- Use the **full path** of the file.
- If BaseCraft has the file open, add `ReadOnly=1;` to the connection string.
- SQLite stores dates as text or numbers. Convert the columns in Power Query.
- Power BI Service needs an on-premises data gateway with the driver installed.

> **Note:** This is a read path for reporting. To change data, use BaseCraft: it enforces field rules and relationships that a direct connection bypasses.

## See also

[Import and Export](Import-and-Export) · [Linked Tables](Linked-Tables) · [Security and Trusted Folders](Security-and-Trusted-Folders) · [Troubleshooting](Troubleshooting)
