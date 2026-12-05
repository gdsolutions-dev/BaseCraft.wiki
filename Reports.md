Reports turn your tables and queries into formatted pages: lists, invoices, grouped summaries with totals, and labels. You preview them on screen, print them or save them as PDF.

<p align="center"><img src="https://raw.githubusercontent.com/gdsolutions-dev/BaseCraft/main/docs/images/report-preview.png" alt="Report preview with grouping and subtotals" width="700"></p>

## Create a report

### Instant report (AutoReport)

1. In the Navigation Pane, select the table or query. (If none is selected, BaseCraft asks you to choose one.)
2. On the **Create** tab, in the **Reports** group, click **Report**.

BaseCraft builds a tabular report on all the columns of the source: a title, the date and time, column labels, one line per record and a page number. It opens in Print Preview. The report is not saved yet: it is saved when you close its tab and answer Yes, or when you press Save. The proposed name is the name of the source.

If the columns do not fit the width of a portrait page, the report is made landscape.

### Other ways to start

In the **Reports** group of the **Create** tab:

| Button | What it does |
|---|---|
| **Report Design** | A new report in Design view. |
| **Blank Report** | A new report in Design view, with the Field List shown. |
| **Report Wizard** | Asks for the fields, up to four grouping levels, up to four sort fields, the summary values (*Detail and Summary* or *Summary Only*), the layout and orientation, and a title. You can then preview the report or modify its design. |
| **Labels** | The label wizard: label size, columns, lines of text with fields, sort fields and a name. See [Print mailing labels](#print-mailing-labels). |

## The views of a report

| View | Use it to |
|---|---|
| **Print Preview** | See the pages as they will print. Opening a report from the Navigation Pane shows it here. |
| **Layout View** | Adjust the design on live data, in one continuous flow. See [Layout View](Layout-View). |
| **Design View** | Build the report with its bands. |

Right-click a report in the Navigation Pane for **Open**, **Layout View**, **Design View**, **Export** › **PDF**, **Print...** and **Print Preview**.

## Design view and bands

<p align="center"><img src="https://raw.githubusercontent.com/gdsolutions-dev/BaseCraft/main/docs/images/report-design.png" alt="Report Design view and Property Sheet" width="700"></p>

A report is made of **bands** (sections). Each band prints at a given place:

| Band | Prints |
|---|---|
| **Report Header** | Once, at the start of the report. |
| **Page Header** | At the top of every page. |
| **Group Header** | Before each group. |
| **Detail** | Once per record. |
| **Group Footer** | After each group (subtotals). |
| **Page Footer** | At the bottom of every page. |
| **Report Footer** | Once, at the end (grand totals). |

To show or hide the paired bands, right-click any section bar and choose **Page Header/Footer** or **Report Header/Footer**. Deleting a band also deletes its controls, after a confirmation.

### Add controls

1. Set the report's **Record Source** in the Property Sheet (a table, a query or SQL text).
2. Click **Add Existing Fields** in the **Tools** group and drag fields onto the Detail band. You get a text box and a label for each field.
3. Use the **Controls** group for labels, text boxes, lines, rectangles, images, charts, subreports and other controls.
4. Use **Logo**, **Title** and **Date and Time** (**Header / Footer** group) to add them to the report header.

A text box can hold a field or an expression such as `=[Qty]*[Price]`. See [Expressions](Expressions).

Report controls are printed, so some behave differently from forms: command buttons are never drawn, and the **Event** properties of controls do not run. A report prints on white whatever the theme (see [Themes](Themes)).

### Property Sheet

Click **Property Sheet** (or press F4). Useful report and band properties:

| Property | What it does |
|---|---|
| **Record Source** | The data of the report. |
| **Caption** | The title of the report window. |
| **Can Grow**, **Can Shrink** | Lets a band or text box grow or shrink to its content. |
| **Keep Together** | Avoids splitting a band across pages. |
| **Force New Page** | *None*, *Before Section*, *After Section* or *Before & After*. |
| **Repeat Section** | Repeats a group header at the top of each page. |
| **Alternate Back Color** | Colors every other row (or group). |
| **Picture** rows | A background picture on every page. See [Images](Images). |
| **On Open**, **On Load**, **On No Data**, **On Close**, **On Format**, **On Print** | Events. See [Macros and Events](Macros-and-Events). |

## Group, sort and total

### Open the Group, Sort, and Total pane

In the **Grouping & Totals** group, click **Group & Sort**. The pane **Group, Sort, and Total** opens under the report. Choose the report's record source first.

### Group the records

1. In the pane, click **Add a group** and select a field or type an expression.
2. Choose the order: for text *with A on top* or *with Z on top*, for numbers *from smallest to largest* or *from largest to smallest*, for dates *from oldest to newest* or *from newest to oldest*.
3. Choose whether the group has a **Header** section and a **Footer** section.
4. Choose **Keep together**: *do not keep group together on one page*, *keep whole group together on one page*, or *keep header and first record together on one page*.
5. Use **Move up**, **Move down** and **Delete** on a level to reorder or remove it.

The group header and footer bands appear as **Group Header: <field>** and **Group Footer: <field>**.

### Sort the records

Click **Add a sort**, select a field and choose the order. Sort levels order the records inside the groups.

### Add totals

1. In the Detail band, select one text box that shows a number field.
2. In the **Grouping & Totals** group, click **Totals**.
3. Choose *Sum*, *Average*, *Count Records*, *Count Values*, *Max*, *Min*, *Standard Deviation* or *Variance*.

BaseCraft adds a text box with the matching expression (for example `=Sum([Amount])`) in each group footer and in the report footer, creating the Report Header/Footer pair if needed. A total that already exists is left alone. A total is not allowed in every section; the report warns when it is misplaced.

### Hide details

Click **Hide Details** to hide the Detail band and work on a summary view.

## Number the pages

1. Click **Page Numbers** in the **Header / Footer** group.
2. Choose the **Format**: *Page N* or *Page N of M*.
3. Choose the **Position**: *Top of Page [Header]* or *Bottom of Page [Footer]*.
4. Choose the **Alignment** (*Left*, *Center*, *Right*) and whether to **Show Number on First Page**.

## Subreports

A subreport shows another report inside this one, for example the lines of each invoice.

1. Add a **Subform/Subreport** control to the Detail band (or another band).
2. Set its **Source Object** to the other report.
3. Set **Link Master Fields** and **Link Child Fields**.
4. Click **Subreport in New Window** to open it on its own.

A subreport grows to its content by default. If the subreport cannot be found or read, or if it contains the report itself (or goes beyond seven levels), it is not printed and a warning says why.

## Preview, print and export

In Print Preview, the **Print Preview** tab has:

- **Print**: sends the report to a printer.
- **Size**, **Margins**, **Print Data Only**, **Portrait**, **Landscape**, **Columns** and **Page Setup**: see [Printing and PDF](Printing-and-PDF).
- **Zoom**, **One Page**, **Two Pages** and **More Pages**.
- **Refresh**, **Excel**, **Text File**, **PDF** and **More**: export the data or the pages.
- **Close Print Preview**.

The bar at the bottom of the preview moves between pages (First page, Previous page, Current page, Next page, Last page).

A parameter query used as record source asks for its parameters before the report is formatted.

### Warnings

Under the preview, a **Warnings** line lists problems found when laying out the report, for example an unknown field, an invalid expression, a report wider than the printable area of the page, a missing character in the font, a font that is not embedded (its text is measured and printed in Liberation Sans), or a shared image that is no longer in the gallery.

### Limits

A report stops at 10,000 pages. If it is too large to print or export in one go, filter its record source.

## Print mailing labels

1. In the Navigation Pane, select the table or query with the addresses (optional).
2. On the **Create** tab, in the **Reports** group, click **Labels**.
3. Choose the label size (or a custom one: width, height, labels across, margins), the font size and the lines of the label. Type text and add fields with **Insert field...**.
4. Choose the sort fields, then name the report.
5. Open the labels in preview to see them as they will print.

See also: [Forms](Forms), [Printing and PDF](Printing-and-PDF), [Layout View](Layout-View), [Themes](Themes), [Charts](Charts), [Queries](Queries), [Expressions](Expressions)
