Move data in and out of BaseCraft with text files (delimited or fixed width), Excel workbooks and XML files, and copy objects between tables, queries and other objects with Cut, Copy and Paste.

All import and export commands are on the **External Data** tab. Importing needs a database that is not read-only.

## Import a text file

1. Click **External Data** › **Import & Link** › **Text File**. The **Import Text File** wizard opens.
2. **Data source and destination.** Under **File name**, type a path or click **Browse…**. Then choose the **Destination**:
   - **Import the data into a new table**;
   - **Append a copy of the records to the table:** (choose the table);
   - **Link to the data source by creating a linked table** (see [Linked Tables](Linked-Tables)).
3. **Data format.** BaseCraft guesses the format and shows the **Encoding read**. If it is wrong, choose **Delimited** (characters such as commas or tabs separate the fields) or **Fixed width** (fields are aligned in columns).
4. **Field delimiter** (delimited files). Choose **Tab**, **Semicolon**, **Comma**, **Space** or **Other**, a **Text qualifier**, and whether **First row contains field names**. The preview shows the result.
5. **Field widths** (fixed-width files). Click the ruler to add a break between fields, drag a break to move it, double-click it to remove it.
6. **Field options.** Select a column in the preview, then set the **Field name**, the **Data type** (Short Text, Long Text, Long Integer, Double, Currency, Date/Time or Yes/No), whether it is **Indexed**, or tick **Do not import field (skip)**. When you append to a table, choose the **Destination field** of each column instead.
7. **Primary key.** Choose **Let BaseCraft add a primary key**, **Choose my own primary key**, or **No primary key**. (This step appears only when you import into a new table.)
8. **Finish import.** Type the table name and click **Finish**. A message tells you how many records were imported. Rows that could not be imported are listed in a table named `<table>_ImportErrors` (columns **Error**, **Field**, **Row**).

Click **Advanced…** at any step to open the **Import specification** box: file format, **Encoding** (Automatic detection, UTF-8, Windows-1252, UTF-16 LE), **Date order**, **Date delimiter**, **Time delimiter**, **Four-digit years**, **Leading zeros in dates**, **Decimal symbol** and **Thousands separator**. Use **Save As…** to save these settings under a name and **Specs…** to open one again.

> **Note:** A text file larger than 2 GiB cannot be imported. A file larger than 100 MiB cannot be linked.

## Import an Excel workbook

1. Click **External Data** › **Import & Link** › **Excel**. The **Import Excel Workbook** wizard opens.
2. Choose the `.xlsx` or `.xlsm` file and the destination, as for a text file.
3. **Worksheet to import.** Choose the worksheet from **Worksheets in the workbook**. The preview shows its first rows. Tick or untick **First row contains column headings**.
4. Go through **Field options**, **Primary key** and **Finish import**, as above.

Older `.xls` files are not read. A workbook larger than 100 MB is refused.

## Import an XML file

Click **External Data** › **Import & Link** › **XML File**. BaseCraft reads XML files made of records with simple fields, as BaseCraft and Access write them (a root element holding repeated record elements; 100 MB at most; no DTD). The wizard is the same as for text files.

## Append to an existing table

You can also start from the table: right-click it in the Navigation Pane, choose **Import** › **Excel**, and the wizard opens with the append destination already chosen for that table.

## Save and repeat an import

On the last step of the wizard, tick **Save import steps** to keep the settings. For an export, tick **Save export steps** in the box that confirms the export. To run an import again, click **External Data** › **Import & Link** › **Saved Imports**. A saved export is run with **External Data** › **Export** › **Saved Exports** (the **Run** and **Delete** buttons).

## Export

Select a table or query in the Navigation Pane (or open it), then use the **Export** group of the **External Data** tab:

| Button | Result |
|---|---|
| **Excel** | An `.xlsx` workbook. |
| **Text File** | A delimited text file. |
| **PDF** | A PDF (see [Printing and PDF](Printing-and-PDF)). |
| **XML File** | An XML file. |
| **More** | An HTML document. |

You can also right-click a table or query in the Navigation Pane and choose **Export** › **Text File** or **Excel**.

The same buttons work from an open datasheet and from the Print Preview of a report (**Data** group). An action query has no data and cannot be exported.

### Text File options

The **Export – Text File** box offers:

- **Field delimiter**: **Comma**, **Semicolon**, **Tab** or **Vertical bar**;
- **Text qualifier** (or none);
- **First row contains field names**;
- **Encoding**: **UTF-8 with BOM (Excel)**, **UTF-8** or **Windows-1252 (ANSI)**.

When the file is written, BaseCraft shows how many records were exported. It warns you if characters were missing from the chosen encoding (replaced by `?`), or if values contain the delimiter or a line break without a text qualifier, since the file may then be read back wrongly.

### Excel limits

An Excel sheet holds at most 1,048,575 data rows. If the source has more, BaseCraft refuses and suggests exporting to a text file or filtering first. A text longer than 32,767 characters is cut, and BaseCraft tells you how many.

## Cut, Copy and Paste of objects

In the Navigation Pane you can copy or move objects, inside the open database.

To copy an object:

1. Right-click it and choose **Copy…**.
2. Right-click in the Navigation Pane and choose **Paste**.
3. In the **Paste** box, type the **Name** of the new object (the default is `Copy Of <name>`).

For a table, you also choose how to copy it:

- **Structure only**;
- **Structure and data**;
- **Append data to existing table**: then enter the name of another existing table. BaseCraft tells you how many records were appended and how many were refused.

To move an object, right-click it and choose **Cut**, then **Paste** (the **Paste (move)** box lets you give it a new name).

A linked table has no Cut, Copy or Paste: its structure belongs to its source. A read-only database offers no Cut or Paste.

## Export from other places

- **Print Preview** and PDF export of reports: see [Printing and PDF](Printing-and-PDF).
- To export a table as an Excel workbook from a macro, see the **ExportWithFormatting** action in [Macros and Events](Macros-and-Events).
- Command-line creation of tables and rows from a JSON script: see [Command Line](Command-Line).

See also: [Linked Tables](Linked-Tables), [Importing from Access](Importing-from-Access), [Datasheet](Datasheet), [Tables](Tables), [Printing and PDF](Printing-and-PDF).
