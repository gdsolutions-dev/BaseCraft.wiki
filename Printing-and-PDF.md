Print a report on paper or save it as a PDF, set the page size and margins, and start a print from a macro or from Python.

BaseCraft lays out a report once and uses the same pages for Print Preview, the printer and the PDF. A PDF made with the embedded fonts looks the same on every computer.

## Preview a report

1. In the Navigation Pane, double-click the report (or right-click it and choose **Print Preview**).
2. Use the bar at the bottom to move between pages, and **Zoom**, **One Page**, **Two Pages** or **More Pages** on the **Print Preview** tab to change the zoom.
3. To close the preview, click **Close Print Preview**.

> **Note:** The default zoom of the preview (*Fit to window* or *100%*) is set in File › Options › General, under **Print Preview zoom**.

## Print a report

From the preview:

1. Open the report in Print Preview.
2. On the **Print Preview** tab, click **Print**.
3. Choose the printer and its settings in the print dialog of your system.

Without opening the report: right-click it in the Navigation Pane and choose **Print...**. Printing goes through the system print dialog.

A progress box, **Preparing the report**, shows while a long report is laid out. You can cancel it before the dialog appears. Only one print or export runs at a time.

If printing fails, BaseCraft says "Printing failed."

## Save a report as PDF

From the preview:

1. Open the report in Print Preview.
2. In the **Data** group of the **Print Preview** tab, click **PDF**.
3. Choose the file name and folder.

You can also right-click the report in the Navigation Pane and choose **Export** › **PDF**. BaseCraft confirms with "The PDF file was saved."

What the PDF contains:

- The pages as shown in the preview, with the report's page size and margins.
- Charts and pictures, including the background picture.
- Always the **light** palette of the theme, whatever the app's dark mode.
- The embedded fonts. A font that is not embedded is replaced by Liberation Sans, and the report's **Warnings** line says so.

> **Note:** If an embedded font cannot be loaded, the report is neither printed nor exported, and BaseCraft says so.

## Set the page size and margins

The **Page Setup** tab (also the **Print Preview** tab) has these commands:

| Command | What it does |
|---|---|
| **Size** | Chooses the paper size. A4 is the default. Letter, Legal, A5, B5, envelopes, cards and other sizes are available. |
| **Margins** | **Normal**, **Wide**, **Narrow** or **Custom Margins...** |
| **Show Margins** | Shows or hides the margins. |
| **Print Data Only** | Prints the data without the labels and decoration. |
| **Portrait**, **Landscape** | The orientation. |
| **Columns** | Opens the Columns tab of Page Setup. |
| **Page Setup** | Opens the dialog below. |

Ready-made margins (rounded): **Normal** about 1.9 cm top and bottom and 0.9 cm left and right, **Wide** about 2.5 cm top and bottom and 1.9 cm left and right, **Narrow** about 0.6 cm all around. A new report uses 1 cm all around, unless you changed the defaults (see below).

### The Page Setup dialog

To open it, click **Page Setup** on the **Page Setup** or **Print Preview** tab. It has three tabs:

- **Print Options**: the **Margins (cm)** (Top, Bottom, Left, Right; each between 0 and 10 cm) and **Data only**.
- **Page**: **Orientation** (Portrait or Landscape) and the paper **Size**.
- **Columns**: for labels or lists in several columns.
  - **Number of columns** (1 to 10) and **Column spacing (cm)** (0 to 10).
  - **Column size**: **Width (cm)** and **Height (cm)**, or **Same as Detail**.
  - **Row spacing (cm)**.
  - **Column layout**: **Down, then across** or **Across, then down**.

The settings are saved with the report.

> **Note:** If the report is wider than the printable area of the page, a warning says so, and the part that overflows is clipped. Make the page landscape, reduce the margins or narrow the controls.

### Default margins for new reports

In File › Options › Client Settings, under **Printing**, set the **Left margin**, **Right margin**, **Top margin** and **Bottom margin** used by new reports.

## Print mailing labels

Create the labels with **Labels** in the **Create** tab (see [Reports](Reports#print-mailing-labels)). Then preview and print them like any report.

## Print a form

A form is printed from code or a macro: the macro action **RunMenuCommand** with the command **Print** prints every record of the form (header, each Detail and footer; at most 5000 records), and **Print Selection** prints the current record. A form shown in Datasheet view cannot be printed this way.

For a printed document with groups, totals and page numbers, build a [report](Reports) instead.

## Print or export from a macro

In a macro (see [Macros and Events](Macros-and-Events)):

- **OpenReport** with **View** set to *Print* sends the report to the printer. *Preview* opens it in Print Preview and *Design* in Design view. A **Where Condition** limits the records.
- **EMailDatabaseObject** saves a report as a PDF and opens a mail draft: you attach the file by hand. Nothing is sent. If no mail program can be opened, BaseCraft says so and shows the folder with the PDF.
- **ExportWithFormatting** writes a table or a query to an Excel workbook (**Output Format**: Excel Workbook).

**EMailDatabaseObject** and **ExportWithFormatting** write files or open programs: they are among the actions that need content to be enabled (see [Security and Trusted Folders](Security-and-Trusted-Folders)).

## Print or export from Python

Macro actions are available in Python through `docmd`, with the action name in snake case and keyword arguments:

```python
docmd.open_report(report_name="Invoices", view="print", where_condition="[Id] = 3")
docmd.run_menu_command(command="print")   # prints the form that has the focus
```

See [Python](Python) and [Macros and Events](Macros-and-Events). Exporting files from Python (`docmd.output_to`) is not available.

## Troubleshooting

| Message | What to do |
|---|---|
| "This report is too large to print or export in one go." | Filter the record source to make the report smaller. |
| "This report exceeds 10,000 pages: layout stops." | Filter the record source or fix the report definition. |
| "The report is wider than the page's printable area." | Landscape, smaller margins, or narrower controls. |

See also: [Reports](Reports), [Forms](Forms), [Import and Export](Import-and-Export), [Themes](Themes), [Macros and Events](Macros-and-Events), [Troubleshooting](Troubleshooting)
