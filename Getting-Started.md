A hands-on tutorial: in about half an hour you build a small customer-and-orders database, and finish with a report saved as a PDF.

You will create a database with two tables (**Customers** and **Orders**), link them, enter data, ask a question with a query, and make a form and a report.

> **Note:** Menu and button names follow the English interface. If you use another language, see [Interface Tour](Interface-Tour) to switch.

## 1. Create the database

1. Start BaseCraft. The **File** screen opens.
2. Click **New**.
3. Choose a folder and a name, for example `Shop`, then confirm.

BaseCraft creates `Shop.basecraft`. All your tables, queries, forms and reports live in this one file. It is a plain SQLite database.

> **Tip:** Use **File › Save As › Back Up Database** from time to time to keep a copy.

## 2. Create the Customers table

1. Click the **Create** tab.
2. In the **Tables** group, click **Table Design**.
3. In the first row, type `CustomerID` under **Field Name** and choose **AutoNumber** under **Data Type**.
4. In the next rows, add these fields:

| Field Name | Data Type |
|---|---|
| `CustomerName` | Short Text |
| `City` | Short Text |
| `Email` | Short Text |

5. Click the row selector of `CustomerID`, then click **Primary Key** on the **Table Design** tab. A key marks the field that identifies each customer.
6. Press **Ctrl+S**. Type `Customers` as the **Table name** and confirm.

The `Customers` table appears in the Navigation Pane.

> **Tip:** If you save a new table without a key, BaseCraft offers to add one (an AutoNumber field named **ID**).

## 3. Create the Orders table

1. On the **Create** tab, click **Table Design** again.
2. Add these fields:

| Field Name | Data Type |
|---|---|
| `OrderID` | AutoNumber |
| `CustomerID` | Number |
| `OrderDate` | Date/Time |
| `Amount` | Currency |

3. Set `OrderID` as the **Primary Key**.
4. Select the `CustomerID` row. In **Field Properties**, check that **Field Size** is **Long Integer** (the default). It must match the AutoNumber it will link to.
5. Press **Ctrl+S** and name the table `Orders`.

## 4. Link the tables

1. Click the **Database Tools** tab, then **Relationships**.
2. The **Relationships** window shows your tables. If one is missing, use **Add Tables** on the **Relationship Design** tab.
3. Drag `CustomerID` from **Customers** onto `CustomerID` in **Orders**.
4. In the **Edit Relationships** dialog, tick **Enforce Referential Integrity**. Optionally tick **Cascade Update Related Fields** or **Cascade Delete Related Records**.
5. Click **Create**.

A line now joins the two tables. With referential integrity, nobody can enter an order for a customer who does not exist. See [Relationships](Relationships).

Close the Relationships window with **Close** on the **Relationship Design** tab.

## 5. Enter data

1. Double-click **Customers** in the Navigation Pane. It opens as a datasheet.
2. Type a name in the first empty row of `CustomerName`, press **Tab**, type a city, and so on. `CustomerID` fills itself in.
3. Move to the next row with **Tab** or the arrow keys. Each row is saved when you leave it.
4. Add four or five customers.
5. Open **Orders** and add some orders. In `CustomerID`, type the number of an existing customer.

> **Tip:** Press **F2** to edit a value instead of replacing it. Press **Esc** to undo your entry. All shortcuts are in [Keyboard Shortcuts](Keyboard-Shortcuts). See [Datasheet](Datasheet) for sorting and filtering.

## 6. Ask a question with a query

Goal: list each order with the customer's name and city.

1. On the **Create** tab, click **Query Design**.
2. In the **Add Tables** dialog, select **Customers**, click **Add Selected Tables**, do the same for **Orders**, then click **Close**. The tables show a join line.
3. In the grid, set a column by choosing the fields in the **Field:** row: `CustomerName`, `City` (from Customers), `OrderDate`, `Amount` (from Orders). Double-clicking a field in a table box also adds it.
4. In the **Sort:** row of `OrderDate`, choose **Descending**.
5. In the **Criteria:** row of `Amount`, type `>100` to keep only larger orders.
6. Click **Run** on the **Query Design** tab.
7. Press **Ctrl+S** and name the query `LargeOrders`.

Switch back with **Design View** on **Home**. See [Queries](Queries) and [Expressions](Expressions).

## 7. Make a form (AutoForm)

1. In the Navigation Pane, click **Customers**.
2. On the **Create** tab, click **Form**.

BaseCraft builds a form with one field per column and opens it in **Form View**. If you have not selected an object, it asks you to choose a table or query.

3. Use the **Record:** bar at the bottom to move between customers, or press **Page Down** and **Page Up**.
4. Press **Ctrl+S**. Accept the proposed name or type your own.

To change the design, click **Design View** in the **Views** group of **Home**. See [Forms](Forms).

## 8. Make a report (AutoReport)

1. In the Navigation Pane, click the query `LargeOrders`.
2. On the **Create** tab, click **Report**.

BaseCraft builds a tabular report and opens it in **Print Preview**.

3. Press **Ctrl+S** to save it. Accept the proposed name or type your own.

To refine the layout, switch to **Design View**. See [Reports](Reports).

![Report preview](https://raw.githubusercontent.com/gdsolutions-dev/BaseCraft/main/docs/images/report-preview.png)

## 9. Export to PDF

1. With the report open in Print Preview, click **PDF** in the **Data** group of the **Print Preview** tab. (From the Navigation Pane you can also right-click the report and choose **Export** › **PDF**, or use **External Data** › **PDF**.)
2. Choose where to save the file.
3. BaseCraft confirms: **The PDF file was saved.**

Send the PDF by email, or use **Print** on the **Print Preview** tab to print. See [Printing and PDF](Printing-and-PDF).

## What next

- Look around the window: [Interface Tour](Interface-Tour).
- Bring your data from another tool: [Importing from Access](Importing-from-Access) or [Import and Export](Import-and-Export).
- Make forms and reports prettier: [Themes](Themes), [Images](Images), [Charts](Charts).
- Automate: [Macros and Events](Macros-and-Events) and [Python](Python).

See also: [Installation](Installation), [Tables](Tables), [Relationships](Relationships), [Queries](Queries), [Forms](Forms), [Reports](Reports).
