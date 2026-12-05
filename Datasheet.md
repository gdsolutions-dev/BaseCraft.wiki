The Datasheet shows the records of a table or query as rows and columns, like an Excel sheet, and is where you enter and edit data.

![Datasheet, sorted and filtered](https://raw.githubusercontent.com/gdsolutions-dev/BaseCraft/main/docs/images/datasheet.png)

## Open a datasheet

Double-click a table or a query in the Navigation Pane. From Design view, click **Datasheet View** on the **Home** tab (or **Table Design** tab) to switch.

## Enter and edit data

To add a record:

1. Go to the last row, the one marked **(New)**, or click **New** in the **Records** group of the **Home** tab.
2. Type a value in a cell. Press Tab to go to the next field.
3. Leave the row to save it.

Each row is saved as a whole when you leave it, as in Access. While you edit, the record is in a pending state. If the data breaks a rule (Required, Validation Rule, Input Mask, a duplicate in a unique index, a missing parent record), BaseCraft shows the message of the field and keeps you on the row.

- **Esc** cancels the changes of the current cell, then of the whole pending row.
- **Save** (Ctrl+S) saves the record right away.
- **F2** switches a cell between selecting its whole content and editing it.
- Pasting is limited to one row at a time.
- Fields with a lookup show a list to choose from, Yes/No fields show a check box, and Attachment and Hyperlink fields have their own editors.
- A calculated field and an AutoNumber are read-only.

The keys that move the selection (Enter, arrows) can be changed in [Options](Options).

> **Note:** If another person has changed or deleted the record in the meantime (split database, server tables), BaseCraft shows the Write Conflict dialog with **Save Record**, **Copy to Clipboard** and **Drop Changes**.

## Navigate

The bar at the bottom shows **Record: n of N**, with buttons for **First record**, **Previous record**, **Next record**, **Last record** and **New record**, and the filter state (**Filtered** or **Unfiltered**). Click the filter state to turn the filter on or off.

On the **Home** tab, **Go To** offers First, Previous, Next, Last and New.

## Sort

To sort:

1. Click in a column.
2. On the **Home** tab, in **Sort & Filter**, click **Ascending** or **Descending**.

To remove the sort, click **Remove Sort**. The column menu also offers **Sort A to Z** and **Sort Z to A** (numbers: **Sort Smallest to Largest**, dates: **Sort Oldest to Newest**).

## Filter

There are several ways to filter:

- **Filter by Selection.** Select a cell, click **Selection** in **Sort & Filter**, then choose **Equals**, **Does Not Equal**, and for text also **Contains** or **Does Not Contain**. On an empty cell, the choices are **Is Blank** and **Is Not Blank**.
- **Column filter.** Click **Filter** on a column to get the column menu: tick the values you want to keep in the list (including **(Blanks)** and **(Select All)**), or use **Text Filters**, **Number Filters** or **Date Filters** to type a criterion. Click OK to apply.
- **Clear a filter.** Choose **Clear filter from** the field name, or click **Advanced** then **Clear All Filters**.
- **Toggle Filter** turns the current filter on and off without losing it.

> **Note:** If too many values are ticked, BaseCraft asks you to use a Text, Number or Date filter instead.

## Find and Replace

Press Ctrl+F or click **Find** on the **Home** tab to open **Find and Replace**.

1. Type the text in **Find What**.
2. In **Look In**, choose **Current field** or **Current document**.
3. In **Match**, choose **Any Part of Field**, **Whole Field** or **Start of Field**.
4. In **Search**, choose **All**, **Up** or **Down**. Tick **Match Case** or **Search Fields As Formatted** if needed.
5. Click **Find Next**.

For **Replace**, open the **Replace** tab (or click **Replace** on the ribbon), type the new text in **Replace With**, then click **Replace** or **Replace All**. **Replace All** cannot be undone; BaseCraft asks you to confirm and then reports the number of replacements.

> **Note:** Find and copy cover the first 100,000 records.

## Delete records

1. Select one or more rows (click the row selector), or click in a row.
2. Press Delete, or click **Delete** in the **Records** group.
3. Confirm. Deleting cannot be undone.

If the table is the parent in a relationship, the message tells you what will happen:

- With **Cascade Delete Related Records**, the related records are deleted too.
- Without it and with referential integrity, the delete is refused: "Cannot delete: related records exist in the table …". Nothing is deleted.

See [Relationships](Relationships).

## Columns: width, hide, freeze

On the **Home** tab, in **Records**, click **More** to get:

| Command | What it does |
|---|---|
| **Row Height…** | Sets the height of all rows, or **Standard height** |
| **Field Width…** | Sets the width of the selected column (**Standard width**, **Best Fit**) |
| **Hide Fields** / **Unhide Fields…** | Hides the selected columns, or shows hidden ones again |
| **Freeze Fields** / **Unfreeze All Fields** | Keeps the selected columns on screen while you scroll sideways |

You can also drag a column border to resize it. When you close the datasheet, BaseCraft asks whether to save the changes to the layout.

## Totals row

Click **Totals** in the **Records** group to show a **Total** row at the bottom. In each column, choose a function: **None**, Sum, Avg, Count, Max, Min, StDev or Var for numbers, Count, Max and Min for dates, and Count for other types. The totals take the active filter into account.

## Other tools

- **Spelling** checks the spelling of text fields (a dictionary of the interface language is downloaded the first time, which needs an Internet connection).
- **Datasheet Formatting** and the Text Formatting group change the look: font, gridlines, cell effect (**Flat**, **Raised**, **Sunken**), **Alternate Row Color**. Defaults are in [Options](Options).
- **Refresh** reloads the records.

See also: [Tables](Tables), [Relationships](Relationships), [Queries](Queries), [Forms](Forms), [Keyboard Shortcuts](Keyboard-Shortcuts), [Options](Options)
