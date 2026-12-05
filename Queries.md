A query asks a question about your data: which records to show, in which order, with which calculations, or which records to change. You can design a query in a grid or write it in SQL.

![Query Design](https://raw.githubusercontent.com/gdsolutions-dev/BaseCraft/main/docs/images/query-design.png)

## Create a query

1. On the **Create** tab, click **Query Design** (or **SQL Query** to start in SQL view, or **Query Wizard**).
2. In the **Add Tables** dialog, select the tables or queries you need and click **Add Selected Tables**, then **Close**. The dialog has the tabs **Tables**, **Links** and **Queries**, or **All**.
3. Build the query in the grid (see below).
4. Click **Run**, or switch to **Datasheet View**, to see the result.
5. Save the query with Ctrl+S and give it a name.

Open a saved query by double-clicking it in the Navigation Pane. You can use a query anywhere you use a table: as the source of a form, a report or a lookup.

## The Query Design grid (QBE)

The window has two parts: the table panes at the top and the grid at the bottom. A splitter lets you resize them.

- **Add a field:** double-click it in a table pane, or drag it to a column of the grid, or choose it in the **Field:** row of the grid. Choose `*` (**All fields of** the table) to show all fields.
- **Join tables:** when you add tables that have a relationship (see [Relationships](Relationships)), a join line appears. To create one, drag a field onto another. Double-click a join line to open **Join Properties** and choose its type.
- **Remove a table:** use **Remove table** on its pane.

The grid rows are:

| Row | Use |
|---|---|
| **Field:** | The field or expression of the column. To name a calculated column, type `Name: expression`, for example `Total: [Quantity] * [Price]` |
| **Table:** | The source table of the field (show it with **Table Names**) |
| **Total:** | The grouping function (shown after clicking **Totals**) |
| **Sort:** | **Ascending**, **Descending** or **(not sorted)** |
| **Show:** | Tick to show the column in the result |
| **Criteria:** and **or:** | The conditions that records must satisfy |

Criteria on the same row are combined with **And**; criteria on different rows (**or:**) are combined with **Or**. Criteria use the [expression](Expressions) syntax: `>100`, `"Paris"`, `Like "A*"`, `Between #2026-01-01# And #2026-12-31#`, `Is Null`.

Use **Insert Columns** and **Delete Columns** (and **Insert Rows** and **Delete Rows**) on the **Query Design** tab to rearrange the grid. **Return** and the Property Sheet set properties such as **Top Values**, **Unique Values**, **Output All Fields** and **Column Headings**.

> **Note:** The grid is built from the SQL text. If a query is too complex for the grid, BaseCraft shows "This query can only be shown in SQL view."

## SQL view

Click **SQL View** (in the **Views** group of the **Home** tab or the **Results** group of **Query Design**) to see and edit the SQL of the query. The dialect is close to Access SQL: `SELECT`, `FROM`, `WHERE`, `GROUP BY`, `HAVING`, `ORDER BY`, joins, subqueries, `UNION [ALL]`, `TRANSFORM … PIVOT` and the `PARAMETERS` clause. Click **Format SQL** to lay the text out.

Only one statement is accepted, and only the query types in this page. Statements like `CREATE` or `DROP` are refused.

## Select queries

A select query shows records and never changes data. This is the default type (**Select** in the **Query Type** group). In many cases you can edit data in the result datasheet; when the query cannot be updated, BaseCraft says "This Recordset is not updatable."

## Totals and Group By

To summarize data:

1. In Design view, click **Totals** on the **Query Design** tab. A **Total:** row appears.
2. For each column, choose the function: **Group By**, **Sum**, **Avg**, **Min**, **Max**, **Count**, **StDev**, **Var**, **First**, **Last**, **Expression** or **Where**.
3. Use **Group By** for the fields that define the groups, and a function for the values to compute.
4. Choose **Where** on a column to filter records before they are grouped; that column is not shown.

For example, to get total sales per customer: **Group By** on `Customer` and **Sum** on `Amount`.

## Parameter queries

A parameter asks for a value each time the query runs.

- Type a name in square brackets in a criterion, for example `[Enter a city]`. When the query runs, the **Enter Parameter Value** dialog shows that text and asks for the value.
- A name that matches no field is always treated as a parameter, so a typing error in a field name makes the question appear.
- To fix the data type of a parameter, click **Parameters** on the **Query Design** tab and list each **Parameter** with its **Data Type** (dialog **Query Parameters**).
- A criterion can also read a form control, such as `[Forms]![Orders]![CustomerID]`. When the form is open, the value is taken from it without asking.

## Crosstab queries

A crosstab summarizes data in a table with row headings and column headings.

1. Click **Crosstab** in the **Query Type** group. A **Crosstab:** row appears.
2. In that row, choose **Row Heading** for the fields down the left, **Column Heading** for the field across the top (only one), and **Value** for the calculated field (with a **Total:** function such as **Sum**).
3. Run the query.

You can type fixed column headings in the Property Sheet (**Column Headings**). A crosstab has at most 254 column headings.

## Union queries

Click **Union** to write a query that stacks the results of several selects. It opens in SQL view: type `SELECT … UNION SELECT …`, or `UNION ALL` to keep duplicates.

## Action queries

Action queries change data. Choose their type in the **Query Type** group.

| Type | What it does | Grid row |
|---|---|---|
| **Make Table** | Creates a new table from the result (you give its name; an existing table of that name is replaced after a confirmation) | |
| **Append** | Adds the result records to an existing table | **Append To:** |
| **Update** | Changes values in the records that match | **Update To:** |
| **Delete** | Deletes the records that match | **Delete:** (**From** or **Where**) |

Before running, BaseCraft shows the number of rows concerned, for example "You are about to update 12 rows. You can't undo this. Continue?". After the run, it says how many records could not be changed and why (type conversion failure, key violation, validation rule violation, or related records that block the change).

Action queries respect your relationships and validation rules, so a delete is refused if related records exist, unless the relationship has a cascade.

> **Note:** An action query does not run until you enable content. When you open a database from another source, a security bar says that some active content (macros, action queries, pass-through queries) has been disabled. Click **Enable Content** to allow it, or ask an administrator to trust the folder. Until then, running an action query shows "This action query is blocked: the database's content is not enabled." See [Security and Trusted Folders](Security-and-Trusted-Folders).

## Pass-through queries

A **Pass-Through** query sends text in the server's own SQL language, as you typed it, to a linked PostgreSQL or SQL Server. Choose the server in the Property Sheet (**Connection**), and set **Returns Records**. BaseCraft's validation rules and relationships do not apply to what the server changes. A pass-through that changes data is an action and needs **Enable Content**. See [PostgreSQL](PostgreSQL) and [SQL Server](SQL-Server).

## Query properties

Open the **Property Sheet** (**Query Design** tab) to set:

- **Top Values**: `All`, a number, or a percentage such as `5%`.
- **Unique Values**: remove duplicate rows.
- **Output All Fields**, **Column Headings** (crosstab), and for a pass-through query **Connection**, **Returns Records** and **ODBC Timeout**.

See also: [Tables](Tables), [Relationships](Relationships), [Expressions](Expressions), [Datasheet](Datasheet), [Forms](Forms), [Reports](Reports), [PostgreSQL](PostgreSQL), [Security and Trusted Folders](Security-and-Trusted-Folders)
