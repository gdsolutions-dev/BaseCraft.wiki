Forms are the screens where you enter, view and edit your data: one record at a time, a list of records, or a datasheet, with buttons, lists and subforms around them.

<p align="center"><img src="https://raw.githubusercontent.com/gdsolutions-dev/BaseCraft/main/docs/images/orders-form.png" alt="A form with a subform" width="700"></p>

## Create a form

### Instant form (AutoForm)

1. In the Navigation Pane, select the table or query the form is based on. (If none is selected, BaseCraft asks you to choose one.)
2. On the **Create** tab, in the **Forms** group, click **Form**.

BaseCraft builds a one-column form: a header with the name of the source as title, one bound control and its label for each field, stacked in a layout. It opens in Form view. The form is not saved yet: it is saved when you close its tab and answer Yes, or when you press Save. The proposed name is the name of the source (made unique).

### Other ways to start

In the **Forms** group of the **Create** tab:

| Button | What it does |
|---|---|
| **Form Design** | A new unbound form in Design view. |
| **Blank Form** | A new unbound form in Design view, with the Field List shown. |
| **Form Wizard** | Asks which fields you want, the layout (*Columnar*, *Tabular*, *Datasheet*; *Justified* is shown as Columnar) and a title. You can then open the form or modify its design. |
| **Navigation** | A form with a navigation control, one tab per form of the database (8 at most). Only *Horizontal Tabs* is available. |
| **More Forms** | *Multiple Items* (a Tabular layout), *Datasheet* (the datasheet as default view) or *Modal Dialog* (an unbound form with OK and Cancel buttons). *Split Form* is not available. |

## The views of a form

| View | Use it to |
|---|---|
| **Form View** | Enter and edit data. |
| **Datasheet View** | See the form's records as a datasheet. |
| **Layout View** | Adjust the design on live data. See [Layout View](Layout-View). |
| **Design View** | Build the form. |

Change view with the **Views** group of the ribbon, the status bar buttons, or the right-click menu of the form in the Navigation Pane (**Layout View**, **Design View**).

### Default View

The **Default View** property of the form sets how it opens and how a subform shows:

- **Single Form**: one record at a time.
- **Continuous Forms**: the Detail section repeats for each record.
- **Datasheet**: rows and columns. The form's controls give the columns: **Column Width** and **Column Order** are properties of each bound control.

### Record navigation bar

At the bottom of a form, the navigation bar shows **Record:**, the buttons First record, Previous record, Next record, Last record and New record, the number of the current record with the total (`Record 3 of 40`), and a filter indicator (**No Filter**, or **Filtered** with a button to turn the filter on or off).

To hide the bar, set the form's **Navigation Buttons** property to No.

> **Note:** In File › Options › Client Settings, **Arrow keys navigate to records in continuous forms** (None, Up/Down, Left/Right) controls whether the arrow keys move between records of a continuous form.

## Design view

To open a form in Design view, click **Design View** or right-click the form in the Navigation Pane and choose **Design View**. The contextual tabs **Form Design**, **Arrange** and **Format** appear.

### Sections

A form has three sections:

- **Form Header**: shown at the top, for titles and logos.
- **Detail**: the records.
- **Form Footer**: shown at the bottom.

The header and footer are hidden in a new form. To show or hide them, right-click a header or footer bar and choose **Form Header/Footer**. Hiding them deletes the controls they contain, after a confirmation.

Header items: in the **Header / Footer** group, **Logo**, **Title** and **Date and Time** add a picture, a title and the date and time to the header (it is shown if hidden).

### Add controls

There are three ways to add a control:

1. **From the Controls group**: click a control, then draw it in a section.
2. **From the Field List**: click **Add Existing Fields** in the **Tools** group, then drag a field onto the form. You get a control matching the field type, with its label.
3. **From the Toolbox** of the designer: the same tools as the Controls group, in a vertical bar.

Set the form's data with its **Record Source** property (a table, a query or SQL text).

### Controls of the toolbox

| Control | What it does |
|---|---|
| **Select** | Selects controls. |
| **Text Box** | Shows or edits a field, or a calculated value (`=[Qty]*[Price]`). |
| **Label** | Fixed text. Set its **Hyperlink Address** to an http:, https: or mailto: address to make it a link (**Hyperlink** in the gallery does it for you). In Form view the link opens after asking. |
| **Button** | A command button. Its **On Click** event runs a macro or a Python function. It can have a picture (see [Images](Images)). |
| **Tab Control** | Pages of controls. The **Pages** property lists the pages. |
| **Option Group** | A frame of option buttons (or check boxes, toggle buttons) holding one value. Each button has an **Option Value**. |
| **Option Button**, **Check Box**, **Toggle Button** | A choice, a Yes/No value, or a button that stays pressed. |
| **Combo Box**, **List Box** | A drop-down list and a visible list (see below). |
| **Subform/Subreport** | Shows another form inside this one (see below). |
| **Image** | A picture. See [Images](Images). |
| **Line**, **Rectangle** | Decoration. |
| **Attachment** | Bound to an attachment field. |
| **Navigation Control** | Tabs that open other forms. Its **Navigation Targets** property lists one tab per line, as `Caption|form:Name`. |
| **Insert Page Break** | A page break control. |
| **Insert Image**, **Insert Modern Chart** | The image gallery and the charts. See [Images](Images) and [Charts](Charts). |

> **Note:** **Unbound Object Frame**, **Bound Object Frame** and **Web Browser Control** are not available yet.

### Select, move and size controls

- Click a control to select it, Ctrl+click or Shift+click to add or remove one, or drag a rectangle (the **Selection behavior** option in File › Options › Object Designers chooses *Partially enclosed* or *Fully enclosed*).
- Drag to move, drag a handle to resize.
- **Size/Space**, **Align**, **Bring to Front** and **Send to Back** in the **Sizing & Ordering** group of the **Arrange** tab arrange several controls.
- To keep labels and controls aligned, group them in a layout. See [Layout View](Layout-View).
- Ctrl+Z undoes, and Ctrl+S saves.

Use the **Format** tab for font, colors, number format, background image, **Conditional Formatting** and shape fill and outline.

### Property Sheet

To open the Property Sheet, click **Property Sheet** in the **Tools** group (or press F4). Choose what to edit in the **Selection** list at the top: the form, a section or a control. The tabs are **Format**, **Data**, **Event**, **Other** and **All**.

Key form properties:

| Property | What it does |
|---|---|
| **Caption** | The title of the form window. |
| **Default View** | Single Form, Continuous Forms or Datasheet. |
| **Allow Layout view** | Set to No to disable Layout view. |
| **Record Source** | The table, query or SQL text. |
| **Allow Additions**, **Allow Edits**, **Allow Deletions** | Which changes are allowed. |
| **Data Entry** | Opens on a new record and shows no existing one. |
| **Order By** | The sort the form opens with, as `Field [DESC], ...`. |
| **Record Selectors**, **Navigation Buttons**, **Scroll Bars** | What is shown around the records. |
| **Auto Resize**, **Auto Center**, **Border Style**, **Control Box**, **Min Max Buttons**, **Close Button**, **Pop Up**, **Modal** | How the form window looks and behaves. |
| **Cycle** | What Tab does after the last control: go to the next record (*All Records*), stay on the record (*Current Record*) or return to the page's first control (*Current Page*). |
| **Picture** rows | The background picture. See [Images](Images). |

Key control properties:

| Property | What it does |
|---|---|
| **Control Source** | The field shown, or `=` followed by an expression. |
| **Format**, **Decimal Places**, **Input Mask** | How a value is shown and typed. |
| **Default Value**, **Validation Rule**, **Validation Text** | Checks made by the control. |
| **Enabled**, **Locked**, **Visible** | Availability. |
| **Show Date Picker** | *For dates* (a calendar on date fields) or *Never*. |
| **Text Format** | On a Long Text field: *As the field*, *Plain Text* or *Rich Text*. |
| **Tab Stop**, **Tab Index** | Keyboard order (see below). |
| **Control Tip Text**, **Status Bar Text** | Help shown to the user. |
| **Tag** | Free text for your code. |

The **Event** tab lists the events (On Open, On Current, Before Update, On Click...). See [Macros and Events](Macros-and-Events) and [Python](Python).

## Combo boxes and list boxes

1. Add a **Combo Box** or **List Box**.
2. Set **Row Source Type** to *Table/Query* or *Value List*.
3. Set **Row Source**: a table, a query, SQL text, or the values of the list.
4. Set **Column Count**, **Column Widths** and **Column Heads** if the list has several columns.
5. Set **Bound Column**: the column whose value is stored.
6. For a combo box, set **Limit To List** to Yes to refuse values that are not in the list. The **On Not in List** event lets your code react.

A list longer than the limit is cut, and the form says so. See also lookup fields in [Tables](Tables).

## Subforms

A subform shows related records, for example the lines of an order inside the order form.

1. Create and save the form to show (the child), for example with Default View *Datasheet* or *Continuous Forms*.
2. In the main form's Design view, add a **Subform/Subreport** control.
3. Set its **Source Object** to the child form.
4. Set **Link Master Fields** (fields of the main form's record) and **Link Child Fields** (fields of the subform). BaseCraft proposes linked fields when it finds them, from the [Relationships](Relationships) between the tables.

The subform then shows only the records whose child fields equal the master fields of the current record of the main form. Click **Subform in New Window** to open the child form on its own in Design view.

> **Note:** A new record in a subform needs the main form's record to be saved first. A subform is loaded before the form that holds it, as in Access. Subforms nest up to seven levels. A form cannot contain itself.

## Tab order

Tab order is the order in which the Tab key visits the controls.

1. In Design view, click **Tab Order** in the **Tools** group.
2. Drag the row selectors, or use **Move Up** and **Move Down** (or Alt+Up and Alt+Down). Shift+click selects several rows.
3. Click **Auto Order** to order the controls from top to bottom and left to right.

Each section has its own list. A tab control's pages have their own order (**Tab Order...** in the menu of the page). To skip a control, set its **Tab Stop** to No. **Tab Order** is not available in Layout view.

## Keyboard behavior

- **Default button**: set **Default** to Yes on a command button, and the Enter key clicks it. Enter does not click it while another button or a multi-line text box has the focus.
- **Cancel button**: set **Cancel** to Yes on a command button, and the Esc key clicks it. The control that has the focus first gives back its data (the whole record is not undone).
- **Enter Key Behavior** (text box): *Default* (Enter acts as usual) or *New Line In Field* (Enter adds a line, and the text box is a multi-line one).
- **Move after enter** (File › Options › Client Settings): *Don't move*, *Next field* or *Next record*.
- Tab and Shift+Tab move between controls.

> **Note:** This follows the Access rule. Forms made with an earlier BaseCraft version may behave differently with the Enter and Esc keys.

## Save, run and close

- **Save** (Ctrl+S) stores the design. Closing a form with unsaved design changes asks whether to save.
- Press **Form View** to try the form. Changes to a record are saved when you move to another record or close the form. A text such as "Record changed, not saved yet" shows when a record is dirty.
- To print a form, see [Printing and PDF](Printing-and-PDF).

See also: [Reports](Reports), [Layout View](Layout-View), [Themes](Themes), [Images](Images), [Charts](Charts), [Macros and Events](Macros-and-Events), [Datasheet](Datasheet), [Tables](Tables)
