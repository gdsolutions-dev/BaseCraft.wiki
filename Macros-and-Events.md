Macros let you automate your database without code: you pick actions from a list, set their arguments, and attach the macro to an event of a form, a report, a control or a table.

## Create a macro

1. Click **Create** › **Macro** (Macros & Code group). The Macro Designer opens, and the **Macro Design** tab appears in the ribbon.
2. Click **Add New Action** and choose an action, or pick one in the **Action Catalog**.
3. Fill in the action's arguments.
4. Press **Ctrl+S** and give the macro a name. It appears in the Navigation Pane under *Macros*.

To run a macro, open it and click **Run** on the **Macro Design** tab, or use **Database Tools** › **Run Macro**. The Run Macro dialog asks for a **Macro Name:**; type it, or pick it from the list. A submacro is written `Macro.Submacro`.

## The Macro Design tab

| Group | Buttons |
|---|---|
| Tools | **Run**, **Single Step**, **Convert Macros to Python** |
| Expand/Collapse | **Expand Actions**, **Collapse Actions**, **Expand All**, **Collapse All** |
| Show/Hide | **Action Catalog**, **Show All Actions** |

- **Action Catalog** shows the list of actions, grouped by category, with a **Search** box and a **Program Flow** section (Comment, Group, If, Submacro). Use it to find and add actions.
- **Show All Actions** also lists the actions that are blocked until content is enabled (marked below). Without it, the list offers only the actions that are safe in a database whose content is not enabled.
- **Single Step** runs the macro one action at a time. The **Macro Single Step** box shows the action and its arguments, and lets you go on one action (**Step**), run the rest (**Continue**), or **Stop All Macros**.
- **Run** and **Single Step** are not available for a macro embedded in an event (see below).

## Blocks: conditions, groups, submacros, comments

Besides actions, a macro holds four kinds of blocks:

- **If**: runs its actions only when the condition is true. Use **Add Else If** and **Add Else** for the other branches. The condition is a BaseCraft [expression](Expressions), for example `[TempVars]![Total] > 100` or `[Forms]![Orders]![Status] = "Open"`.
- **Group**: gives a name to a set of actions so you can collapse it.
- **Submacro**: a named macro inside a macro. Run it with `Macro.Submacro`. Submacros come after the macro's actions and cannot be inside another block. Each submacro name must be valid and unique inside the macro.
- **Comment**: a note for yourself.

Use **Move Up**, **Move Down** and **Delete** to arrange items.

A macro can hold up to 10,000 items and 32 nested blocks. BaseCraft refuses to save a macro that breaks these rules and lists the problems.

## Variables and errors

- **SetTempVar** and **RemoveTempVar** / **RemoveAllTempVars** manage temporary variables, read as `[TempVars]![Name]`. They are shared by all macros of the open database (and with Python: see [Python](Python)).
- **SetLocalVar** creates a variable that lives only in the current macro, read as `[LocalVars]![Name]`.
- **OnError** decides what happens when an action fails. **Go To** is **Next** (carry on with the next action), **Macro Name** (run another macro or submacro) or **Fail** (stop with an error).
- **ClearMacroError** clears the last error. Inside an **OnError** handler, `[MacroError]` describes it.

When an action fails and nothing handles it, BaseCraft shows the **Action Failed** box with the macro name, action name, arguments and error number.

Limits: `RunMacro` can nest 20 levels deep, and a macro run stops after 100,000 actions.

## Actions

The list of actions of this version of BaseCraft, by category. An action marked (blocked) is listed only after **Show All Actions** and does not run while the database's content is disabled (see [Enable Content](#enable-content)).

**User Interface Commands**

- **MessageBox**: shows a message. Arguments: Message, Beep, Type (None, Critical, Warning, Question, Information), Title.
- **UndoRecord**: undoes the changes of the current record.

**Macro Commands**

- **RunMacro**: runs another macro or submacro (Macro Name), optionally several times (Repeat Count, or while a Repeat Expression is true).
- **RunCode**: calls a Python function, for example `remise([Price])` (Function Name). (blocked)
- **RunMenuCommand**: Select Record, Copy, Paste, Print (every record of the form) or Print Selection (the current record).
- **SetTempVar**, **RemoveTempVar**, **RemoveAllTempVars**, **SetLocalVar**.
- **OnError**, **ClearMacroError**.
- **StopMacro**: ends this macro. **StopAllMacros** ends all running macros.
- **CancelEvent**: cancels the event that started the macro, when that event can be cancelled.

**System Commands**

- **Beep**.
- **SetWarnings**: turns confirmation messages on or off (Warnings On). (blocked)
- **CloseDatabase**, **Quit**.

**Filter/Query/Search**

- **ApplyFilter**: applies a Where Condition to the form.
- **ShowAllRecords**: removes the filter.
- **FindRecord**: Find What, Match (Any Part of Field, Whole Field, Start of Field), Match Case, Search (Up, Down, All), Search Only Current Field, Find First.
- **SearchForRecord**: finds a record of a form by a Where Condition (Record: Previous, Next, First, Last).
- **Requery**, **RefreshRecord**.
- **OpenQuery**: View (Datasheet or Design) and Data Mode.
- **RunSQL**: runs an action query (INSERT, UPDATE, DELETE, SELECT ... INTO) given as SQL text. (blocked)

**Window Management**

- **CloseWindow**: Object Type and Object Name (empty: the active window).

**Database Objects**

- **OpenForm**: Form Name, View (Form, Datasheet, Design), Where Condition, Data Mode (Default, Add, Edit, Read Only), Window Mode (Normal, Dialog). With **Dialog**, the macro waits until the form is closed.
- **OpenReport**: Report Name, View (Preview, Print, Design), Where Condition.
- **OpenTable**: Table Name, View, Data Mode.
- **GoToControl**: moves the focus to a control.
- **GoToRecord**: Previous, Next, First, Last, Go To (with an Offset) or New, on the active form or a named form.
- **SetProperty**: sets Enabled, Visible, Locked, Left, Top, Width, Height, Fore Color, Back Color, Caption or Value of a control.
- **SetValue**: sets a control or field to the result of an expression (Item, Expression). (blocked)
- **ExportWithFormatting**: exports a table or query to an Excel workbook (Output File). (blocked)
- **EMailDatabaseObject**: exports a report as a PDF and opens a mail draft with To, Cc, Bcc, Subject and Message Text. You attach the PDF by hand; BaseCraft sends nothing. (blocked)

**Data Entry Operations**

- **SaveRecord**, **DeleteRecord**.

Arguments that take text or numbers accept either a literal value or an expression starting with `=`.

## Events: attach a macro to a form, report or control

An event is a moment when BaseCraft can run a macro for you: opening a form, clicking a button, changing a value.

To attach a macro to an event:

1. Open the form or report in Design view and select the object or control. Press **F4** to open the Property Sheet.
2. Click the **Event** tab.
3. Type in the event's box `MacroName` or `MacroName.Submacro`.

Instead of a saved macro, an event can hold:

- an **embedded macro**, which belongs to that control and is stored with the form or report. Click **...** and choose **Macro Builder** (in the Choose Builder box). The Macro Designer opens, titled `Object : Control : Event`. The Property Sheet then shows `[Embedded Macro]`.
- a Python call such as `=remise([Price])`, or `[Event Procedure]` for code-behind. See [Python](Python).

### Events you can use

| Event | On | Can cancel |
|---|---|---|
| On Open, On Load, On Close | form, report | On Open |
| On Current | form | no |
| Before Insert, After Insert | form | Before Insert |
| Before Update, After Update | form, data controls | Before Update |
| On Dirty | form | yes |
| On Delete | form | yes |
| Before Del Confirm, After Del Confirm | form | Before Del Confirm |
| On Click | form, buttons and other clickable controls | no |
| On Dbl Click | form, clickable controls | no |
| On Enter, On Exit | focusable controls | On Exit |
| On Got Focus, On Lost Focus | form, controls that take the focus | no |
| On Change | text boxes, combo boxes, tab controls | no |
| On Not in List | combo boxes | no |
| On Key Down | controls | no |
| On No Data | report | yes |
| On Format, On Print | report sections | yes |

Use the **CancelEvent** action (or `docmd.cancel_event()` in Python) in an event that can be cancelled to stop the operation, for example a Before Update that refuses a value. Events that call each other (an On Current that moves the record, which fires On Current again) stop at 20 levels.

> **Note:** The event list that the Property Sheet shows for a control depends on its type. Only the events that apply to the selected object appear.

## AutoExec: a macro that runs when the database opens

A macro named **AutoExec** runs automatically when you open the database. BaseCraft first applies the database's startup options (title, icon, display form), then runs AutoExec.

To skip the startup options and AutoExec, hold **Shift** while you open the database. This does not work in runtime mode (see [Runtime Mode](Runtime-Mode)).

AutoExec needs enabled content. If it stops on a blocked action, click **Enable Content**: it runs again from its start, once.

## Data macros: macros that belong to a table

A data macro runs inside the table, whenever a record is written, from any form, query or import.

To open the data macros of a table, open the table in Datasheet view and click the **Table** tab. Its buttons:

- **Before Events** group: **Before Change**, **Before Delete**.
- **After Events** group: **After Insert**, **After Update**, **After Delete**.
- **Named Macros** group: **Named Macro**, to create macros you call from the others.

A data macro has its own, smaller set of actions:

- **SetField**: sets a field of the record being saved (Before Change only).
- **CreateRecord**: adds a record in a table (After events only).
- **SetLocalVar**, **RaiseError** (stops the write with an Error Number and Error Description), **RunDataMacro** (runs a named macro), **StopMacro**.
- The blocks **If**, **Group** and **Comment**.

In a data macro you can read the old values of a record as `[Old].[Field]`. A data macro cannot call a Python function or use any interface action. It runs in the same transaction as the write: if it fails, nothing is saved.

## Convert Macros to Python

You can turn a macro into Python code, then edit it freely.

To convert a saved macro:

1. Open the macro in the Macro Designer.
2. Click **Convert Macros to Python** (Tools group). If the macro is new or changed, BaseCraft asks to save it first.
3. In the **Convert Macro** box, choose:
   - **Add error handling to generated functions**: the body of each function runs in a `try`, and a failure shows a message box.
   - **Include macro comments**: comments and group names become `#` lines.
4. Click OK. BaseCraft creates a module named `Converted_Macro_<macro>` (a number is added if the name is taken; an existing module is never overwritten). The macro itself is not changed.

The macro becomes a function named after it, and each submacro becomes a function `<macro>_<submacro>`. Most actions become `docmd.<action>(...)`. Expressions and conditions are kept as `eval_expr("...")` and `eval_cond("...")` so they behave exactly as in the macro.

What cannot be converted is written as `# TODO(convert): ...` followed by `raise NotImplementedError(...)`, so a run fails visibly rather than skipping a step. BaseCraft ends with a message counting these items. Search the module for `TODO`.

The button is disabled for a macro embedded in an event. For those, open the form or report in Design view and click **Tools** › **Convert Macros to Python**: every embedded macro of the object becomes a function of its code-behind module (`cmdValider_Click`, `Form_Open`...) and the events become `[Event Procedure]`. You can undo the design change; the module is saved at once. Events that name a saved macro are not converted. The full details are on the [Python](Python) page.

## Enable Content

Macros, Python code and some queries are active content. In a database you have just opened (and that is not in a trusted folder), BaseCraft disables them and shows a security bar: "Security warning: some active content of this database (macros, action queries, pass-through queries) has been disabled."

Click **Enable Content** in the security bar to let them run. You do not need to reopen the database.

While content is disabled:

- an action that is blocked (see the list above) stops the macro with the message "The action ... is blocked: the content of this database is not enabled. Click "Enable Content" in the security bar."
- Python events do nothing.

You can still open and edit macros while content is disabled. To avoid the bar for databases you trust, see [Security and Trusted Folders](Security-and-Trusted-Folders).

## Macros imported from Access

When you import an Access database, its macros come with it where BaseCraft has an equivalent action. Actions without an equivalent are kept as comments, and the import report lists them. See [Importing from Access](Importing-from-Access).

See also: [Python](Python), [Forms](Forms), [Reports](Reports), [Security and Trusted Folders](Security-and-Trusted-Folders), [Importing from Access](Importing-from-Access), [Command Line](Command-Line).
