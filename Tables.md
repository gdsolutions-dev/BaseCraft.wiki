Tables hold your data. This page shows how to create a table, choose field data types, set field properties, define keys and indexes, and add validation rules.

## Create a table

There are two ways:

1. On the **Create** tab, click **Table Design** to start in Design view, or
2. On the **Create** tab, click **Table** to start in the Datasheet and add fields as you type (see [Table Fields tab](#the-table-fields-tab-from-the-datasheet) below).

Every table lives inside your `.basecraft` file as a real SQLite table with the name you chose.

## Design view

To design a table:

1. Open the table in Design view: click **Table Design** on the **Create** tab, or open an existing table and click **Design View** on the **Home** tab.
2. In the top grid, type a **Field Name**, choose a **Data Type** and, if you want, add a **Description (Optional)**.
3. Select a field to see its **Field Properties** in the lower panel (General and Lookup).
4. Press Ctrl+S, or click **Save**. If this is a new table, BaseCraft asks for the table name.

The **Table Design** tab has these tools:

| Button | What it does |
|---|---|
| **Primary Key** | Makes the selected field(s) the primary key |
| **Builder** | Opens the [Expression Builder](Expressions#the-expression-builder) for the current expression property |
| **Test Validation Rules** | Checks the existing data against the field and table rules |
| **Insert Rows** / **Delete Rows** | Adds or removes field rows in the grid |
| **Modify Lookups** | Edits the Lookup tab of the selected field |
| **Property Sheet** | Shows the table properties (see below) |
| **Indexes** | Opens the Indexes dialog (multi-field indexes) |

> **Note:** If you leave a table without a primary key, BaseCraft says it is not required but highly recommended, and offers to create one.

### Changes keep your data

You can rename a field, change its type, resize it or add and remove fields on a table that already holds data. Before an operation that could lose or alter values, BaseCraft shows a **Data loss** message with the number of rows concerned, so you can cancel. Deleting a field also deletes its data once the table is saved, and you are asked to confirm.

A field that belongs to a relationship cannot be renamed, deleted, or have its type, size or index changed while the relationship exists. Delete the relationship first (see [Relationships](Relationships)).

## Data types

| Data Type | Use it for | Stored in the file as |
|---|---|---|
| **AutoNumber** | A unique number given automatically to each new record | `INTEGER PRIMARY KEY AUTOINCREMENT` |
| **Short Text** | Names, codes, short text (1 to 255 characters; default 255) | `TEXT`, with a length check |
| **Long Text** | Comments and long text; plain or rich text | `TEXT` |
| **Number** | Quantities and measures; size set by **Field Size** | `INTEGER` for Byte, Integer, Long Integer (with a range check); `REAL` for Single and Double; `TEXT` for Decimal (exact) |
| **Currency** | Money amounts | `REAL` |
| **Date/Time** | Dates and times | `TEXT` |
| **Yes/No** | True or false | `INTEGER` (0 or 1), never empty, 0 by default |
| **Hyperlink** | Web addresses and links | `TEXT` |
| **Attachment** | Files attached to a record | `INTEGER` (the id of the set of files) |
| **Calculated** | A value computed from the other fields of the same record | A normal column, written by BaseCraft on every write |

**Number sizes:**

| Field Size | Range |
|---|---|
| Byte | 0 to 255 |
| Integer | -32768 to 32767 |
| Long Integer | -2147483648 to 2147483647 |
| Single, Double | Floating point |
| Decimal | Exact; you set **Precision** (1 to 28) and **Scale** (0 up to the precision) |

> **Note:** A table can have only one AutoNumber field, and it must be the only primary key. The names `rowid`, `oid` and `_rowid_` are reserved for fields, and table or field names cannot start with `bc_`, `bcx_` or `sqlite_`. A name has at most 64 characters and cannot contain `. ! `` ` `` `[ ]`.

### Calculated fields

To add a calculated field:

1. In the **Data Type** list, choose **Calculated**.
2. In the **Expression** property, type an expression that uses the other fields of the table, for example `[Quantity] * [UnitPrice]`. Click the **…** button to use the [Expression Builder](Expressions).
3. Choose the **Result Type**: Short Text, Long Text, Number, Currency, Date/Time or Yes/No.

A calculated field is read-only everywhere. A table's primary key cannot be calculated.

## Field properties

Select a field in Design view to edit these properties in the **General** tab. Which ones you see depends on the data type.

| Property | What it does |
|---|---|
| **Field Size** | Maximum length of a Short Text, or the size of a Number |
| **Decimal Places** | **Auto** or a fixed number of decimals |
| **Format** | How the value is displayed (see below) |
| **Input Mask** | Guides what the user types (see below) |
| **Caption** | The label shown in datasheets and forms instead of the field name |
| **Default Value** | An expression or value given to each new record |
| **Validation Rule** / **Validation Text** | Rule a value must satisfy, and the message shown when it does not |
| **Required** | The field cannot be left empty |
| **Allow Zero Length** | Whether an empty text `""` is accepted (Short Text, Long Text, Hyperlink) |
| **Text Format** | **Plain Text** or **Rich Text** (Long Text) |
| **Indexed** | **No**, **Yes (Duplicates OK)** or **Yes (No Duplicates)** |

### Format

For Number, Currency and AutoNumber fields, choose **General Number**, **Currency**, **Euro**, **Fixed**, **Standard**, **Percent** or **Scientific**. For Date/Time, choose **General Date**, **Long Date**, **Medium Date**, **Short Date**, **Long Time**, **Medium Time** or **Short Time**. For Yes/No, choose **Yes/No**, **True/False** or **On/Off**. You can also type a custom format. Text fields take no named format.

### Default Value

Type a constant (`0`, `"Paris"`) or an [expression](Expressions) such as `Date()`. It is applied when you start a new record.

### Validation Rule and Validation Text

Type a condition such as `>=0` or `Between 1 And 100`. A value that breaks the rule is refused, and the **Validation Text** is shown. When you save the design with a new rule, BaseCraft warns you if existing rows do not satisfy it; the rule then applies to future entries. See [Expressions](Expressions) for the syntax.

### Input Mask

Input masks are available on Short Text, Number, Currency and Date/Time fields. They use Access syntax. A mask needs at least one entry position:

| Character | Meaning |
|---|---|
| `0` | A digit, required |
| `9` | A digit, optional |
| `#` | A digit, space, `+` or `-`, optional |
| `L` | A letter, required |
| `?` | A letter, optional |
| `A` | A letter or digit, required |
| `a` | A letter or digit, optional |
| `&` | Any character, required |
| `C` | Any character, optional |

Other characters are literal text, for example `(000) 000-0000`. A backslash makes the next character literal.

### Required, Indexed and primary key

- **Required** refuses an empty value.
- **Indexed** speeds up searches and sorts. **Yes (No Duplicates)** also forbids duplicate values (a unique index). You cannot create it on a field that already holds duplicates.
- A **primary key** identifies each record. To set it, select the field row (or the rows of a composite key) and click **Primary Key**. A key made of several fields is a composite key.

## Lookup fields

A lookup field shows a list of values to choose from. Lookups are available on Short Text, Number and Yes/No fields.

To make a lookup field:

1. In Design view, select the field and open its **Lookup** tab.
2. Choose a **Display Control**: **Text Box** (no lookup), **List Box** or **Combo Box**. For a Yes/No field you can choose **Check Box**.
3. Choose a **Row Source Type**: **Value List** (you type the items), **Table/Query** (a table, a saved query or an SQL text) or **Field List** (the field names of a table).
4. Fill in **Row Source**. For a value list, separate items with `;`.
5. Adjust **Bound Column**, **Column Count**, **Column Heads**, **Column Widths**, **List Rows**, **List Width** and **Limit To List** as needed. A column of width 0 is hidden, which lets you store an id and show a name.

When you type a value that is not in a **Limit To List** list, BaseCraft refuses it. If **Allow Value List Edits** is on, users can edit a value list with **Edit List Items…**. A column bound to another table can also be set up with **Modify Lookups** on the **Table Design** tab.

## Multi-field indexes

To create an index on several fields:

1. In Design view, click **Indexes** on the **Table Design** tab.
2. Click **Add Index** and type an **Index Name**.
3. In the grid, choose the **Field Name** of each field and its **Sort Order** (**Ascending** or **Descending**). Use **Add Field** and **Remove Field** to change the list.
4. Tick **Unique** to forbid duplicate combinations, or **Primary** to make it the primary key (only one index can be primary).
5. Click OK, then save the table.

An index has at most 10 fields, and a table at most 32 indexes.

## Table properties and the table validation rule

Click **Property Sheet** on the **Table Design** tab to see **Table Properties**: the table **Description**, a **Validation Rule** and **Validation Text**.

The table validation rule is checked on the whole record when it is saved, so it can compare fields, for example `[EndDate] >= [StartDate]`. Use **Test Validation Rules** to check all existing data against the field rules and the table rule. BaseCraft reports how many records fail each rule.

## The Table Fields tab (from the Datasheet)

When a table is open in Datasheet view, the **Table Fields** tab lets you change its structure without opening Design view:

- **Short Text**, **Number**, **Currency**, **Date & Time**, **Yes/No** and **More Fields** add a field after the current column. **Delete** removes the selected field after a confirmation.
- **Name & Caption**, **Default Value**, **Field Size**, **Modify Lookups** and **Modify Expression** edit the selected field. **Data Type** and **Format** have drop-down lists.
- **Apply Currency Format**, **Apply Percent Format**, **Apply Comma Format**, **Increase Decimals** and **Decrease Decimals** are one-click formats.
- **Required**, **Unique**, **Indexed** and **Validation** (Field Validation Rule, Field Validation Message, Record Validation Rule, Record Validation Message) set the validation properties.

> **Note:** If the table is also open in Design view, close or save it before using the Table Fields tab. You can turn the tab off with the option **Enable design changes for tables in Datasheet view** (File › Options › Current Database).

## Linked tables

A linked table (see [Linked Tables](Linked-Tables)) opens in Design view read-only, after a warning.

See also: [Datasheet](Datasheet), [Relationships](Relationships), [Expressions](Expressions), [Queries](Queries), [Linked Tables](Linked-Tables)
