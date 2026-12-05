Python is BaseCraft's replacement for the VBA you would write in Access: modules of functions, an Immediate window, message boxes, and code that reacts to events on your forms, reports and data.

Python runs entirely inside BaseCraft. Nothing needs to be installed on your computer, and it works offline.

## Modules

A module is a named piece of Python code saved in your database, like a macro or a form.

To create a module:

1. Click **Create** › **Module** (Macros & Code group). An editor opens with a new module, `Module1`.
2. Type your code.
3. Press **Ctrl+S** and give the module a name. It now appears in the Navigation Pane under *Modules*. Double-click it to reopen it.

```python
def double(x):
    return x * 2
```

Things to know:

- **Names.** A module name is a valid Python name: letters, digits and `_`, not starting with a digit, and not a Python keyword (`class`, `if`...). BaseCraft tells you when the name is not accepted.
- **Modules can use each other.** If you saved a module called `Outils`, another module writes `import Outils` and calls `Outils.double(3)`.
- **Saving restarts the state of every module.** Variables a module held are forgotten each time you save any module, so a module never works from stale code. The variables you created in the Immediate window stay; after a save, names brought in with `from module import name` keep the old version until you import them again.
- **Do not reuse a standard Python name.** A module called `math`, `random` or `json` is saved, but `import math` still gives you Python's own `math`, never yours.
- **A mistake in the code still saves.** If the code has a syntax error, the module is saved anyway and a bar under the editor shows the line and the message. Fix it and save again.
- If Python is not available at the moment you save, the module is saved too; its list of functions is simply not refreshed until the next save.

## The Immediate window

Press **Ctrl+G** (or **Create** › **Python Editor**) to open the Immediate window at the bottom of the screen. Press Ctrl+G again to hide it; its content is kept.

| You type | What happens |
|---|---|
| `?2+2` | Prints the value of the expression: `4` |
| `x = 5` | Runs the statement. `x` stays available for the next lines. |
| `import Outils` then `?Outils.double(21)` | Uses your modules: prints `42` |
| `?1/0` | Prints the error, here `ZeroDivisionError` |

Press the **Up** and **Down** arrows to bring back the lines you typed before.

The first line you run in a session takes a few seconds, while Python starts. The input is greyed out until it is ready.

> **Note:** If Ctrl+G does nothing, the database's *Use Access special keys* option is off. Use **Create** › **Python Editor** instead.

## Message boxes and input boxes

```python
answer = msgbox("Delete this?", "yes_no")
name = inputbox("Your name?")
```

`msgbox(prompt, buttons="ok", title="BaseCraft", icon=None, default=None)` shows a message and returns what the user clicked, as a word. `default` is the number of the button (1 = the first from the left) that has the focus when the box opens, so Enter chooses it: `msgbox("Delete?", "yes_no", default=2)` opens on No.

| `buttons` | Buttons shown | Possible answers |
|---|---|---|
| `"ok"` | OK | `ok` |
| `"ok_cancel"` | OK, Cancel | `ok`, `cancel` |
| `"yes_no"` | Yes, No | `yes`, `no` |
| `"yes_no_cancel"` | Yes, No, Cancel | `yes`, `no`, `cancel` |
| `"retry_cancel"` | Retry, Cancel | `retry`, `cancel` |
| `"abort_retry_ignore"` | Abort, Retry, Ignore | `abort`, `retry`, `ignore` |

`icon` can be `None` (default), `"critical"`, `"warning"`, `"question"` or `"information"`.

If the user closes the box without clicking a button (Escape or the close button), the answer is the same as clicking **Cancel** when there is one, otherwise **OK**, otherwise **No**. For Abort/Retry/Ignore it is `abort`.

`inputbox(prompt, title="BaseCraft", default="")` asks for a text and returns it, or `None` if the user cancels.

## Stopping a program: Ctrl+Break

If a program runs too long (`while True: pass`), the window is greyed out after two seconds and an **Interrupt** button appears. Click it or press **Ctrl+Break** (Ctrl+Pause on most keyboards): Python stops with `KeyboardInterrupt`.

While Python runs, the other keyboard shortcuts (Ctrl+S, F11...) do nothing. If Python still does not stop two seconds after the interruption, BaseCraft restarts it and tells you. The state held by your modules is then lost; your saved modules are not.

## Packages: numpy and pandas

`numpy` and `pandas` come with BaseCraft. Just `import numpy` or `import pandas`. They load the first time you import them, in a few seconds, and need no internet connection. No other package is available, and nothing can be installed.

## Calling Python from events

In the Property Sheet (**Event** tab), type a call instead of a macro name:

```
=remise([Prix]; [Client])
```

The name is a function exported by one of your modules (the module name is not needed). The arguments are ordinary BaseCraft expressions, evaluated when the event fires: `[Field]`, `[Forms]![F]![Control]`, `[TempVars]!x`, constants. In a French BaseCraft the separator is `;`; the call is stored the same way in every language.

You can also click **...** next to the event. On an empty event BaseCraft first asks **Choose Builder**: *Macro Builder*, *Function Builder* or *Code Builder*. The Function Builder lists every function of your modules as `Module.function(parameters)`; OK writes the call for you.

- The function's return value is ignored.
- An event that can be cancelled (Before Update, On Open...) is cancelled when the Python code fails, as for a failing macro, or when it calls `docmd.cancel_event()`.
- A name that is also a built-in expression function (`Left`, `Sum`...) is refused in the Property Sheet. Two modules exporting the same name are both saved; the module editor shows a warning, and the event reports the ambiguity when it fires.
- Like macros, Python events do nothing while content is disabled (see [Security and Trusted Folders](Security-and-Trusted-Folders)).
- Events that call each other stop at the same depth limit as macros, with the same message.
- The **RunCode** macro action runs the same call (`FunctionName`: `remise([Prix])`, with or without the `=`). It needs enabled content.

### Code-behind: `[Event Procedure]`

Instead of `=function()`, an event can be set to `[Event Procedure]`. It runs a function of the object's own module, as Access runs VBA in a form's class module.

- The module is named `Form_<name>` or `Report_<name>` (characters Python does not accept become `_`).
- The function is named `<Control>_<Event>`: `cmdValider_Click`, `Montant_BeforeUpdate`. For the form itself: `Form_Open`, `Form_Current`. For a report: `Report_Open`; for a report section: `Detail_Format`.
- `me` is the object, as in any event. A missing module or function does nothing.

To create it: in the Property Sheet's **Event** tab, choose **...** and **Code Builder**. BaseCraft sets `[Event Procedure]`, creates the module and the function if needed, and opens it. **...** on an `[Event Procedure]` opens it again.

The **View Code** button of the ribbon (form or report in Design or Layout view) opens the function used by the selected control's event, or by the form's event when nothing is selected. With no function bound, it opens the object's code-behind module, creating it.

Code-behind modules appear under *Modules*; their functions are not offered to `=function()` events. The module belongs to its form or report: renaming the object renames the module, copying the object copies the module, and deleting the object deletes the module. Two names that would give the same module name (`A B` and `A_B`) are refused.

## Working with forms, reports and data

### `me`

Inside a function run by an event, `me` is the form (or report) that fired it:

```python
def verifier():
    if me.Montant.value < 0:
        msgbox("Negative amount")
        docmd.cancel_event()
```

`me.Control.value` reads or writes a control; `me.name` is the form's name. Outside an event, `me` raises an error: use `forms["Name"]` instead.

### `event`

A few events give their code more than `cancel_event()`, as Access gives its event procedures arguments. `event` holds them while the function runs:

| Event | `event.` | |
|---|---|---|
| On Not In List (combo box) | `new_data`, `response` | The text typed. Set `response`: `0` no message (the focus stays in the combo box), `1` Access's message (the default), `2` the text was added to the list: the list is read again and the text taken. |
| Before Del Confirm (form) | `response` | `0` deletes without asking, `1` asks (the default). `docmd.cancel_event()` keeps the record. |
| After Del Confirm (form) | `status` | `0` deleted, `1` cancelled by code, `2` cancelled by the user. |
| On Key Down (control) | `key_code`, `shift` | The key, as Windows numbers it (Enter 13, Esc 27, A 65), and `shift`: 1 Shift + 2 Ctrl + 4 Alt. The key has already acted: it cannot be changed or cancelled. |

```python
def Ville_NotInList():
    if msgbox(f"Add {event.new_data}?", buttons="yes_no") == "yes":
        db.open_recordset("Villes").add({"Nom": event.new_data})
        event.response = 2
    else:
        event.response = 0
```

Reading a name the event does not give, or setting one it does not let you set, raises `AttributeError`.

### Object reference

Names of forms, reports and controls are used as stored and are not case-sensitive. `forms.Clients` works for names that are valid Python names and not a member of the object; otherwise write `forms["Nom client"]`.

| In Python | What it does |
|---|---|
| `forms["F"]`, `forms.F`, `"F" in forms`, `len(forms)`, `for name in forms` | The forms that are open. Asking for a form that is not open raises `KeyError`. |
| `form.name` | The form's name. |
| `form["C"].value`, `form.C.value` | Reads or writes a control's value. |
| `ctl.visible`, `enabled`, `locked`, `caption`, `fore_color`, `back_color`, `left`, `top`, `width`, `height` | Reads or writes the property of a control. |
| `form.requery(control=None)`, `go_to_record(record="next", offset=1)`, `go_to_control(name)`, `save_record()`, `undo_record()`, `delete_record()`, `refresh_record()`, `apply_filter(where)`, `show_all_records()` | The form's actions. `delete_record()` asks for confirmation as the user gets it. |
| `reports["R"]`, `reports.R`, `rpt["C"].value` | The reports that are open; reads a control's value. |
| `rpt["C"].visible = ...`, `rpt["C"].value = ...`, `rpt.section.visible = ...`, `rpt.section.height = ...` | In a report's On Format and On Print events only. |
| `me` | The form or report that fired the running event. |
| `screen.active_form`, `screen.active_control` | The active form and control (`None` when there is none). |
| `docmd.<action>(...)` | Runs a macro action (below). |
| `docmd.cancel_event()` | Cancels the event being handled (when it can be cancelled). |
| `docmd.run_macro("M")` | Runs a saved macro. |
| `tempvars["x"]`, `tempvars["x"] = v`, `del tempvars["x"]`, `"x" in tempvars`, `len(tempvars)`, `keys()`, `items()`, `clear()` | Temporary variables, shared with macros. An absent variable is `None`. |
| `eval_expr("[TempVars]![n] & \"x\"")` | Evaluates a BaseCraft expression as a macro would and returns the value. |
| `eval_cond("[TempVars]![n] > 3")` | Evaluates an expression as a macro's `If` condition: `True` only when the macro would take the branch (Null and `False` give `False`). |
| `eval_text("[TempVars]![n]")` | Evaluates an expression and converts it to text as a macro argument is (Null gives `""`, numbers use the regional format). |
| `app.current_project.name`, `app.quit()` | The open database's name; quits BaseCraft. |
| `db.open_recordset(source, params=None)`, `db.execute(sql, params=None)` | Data (below). |

Values go both ways as Python values: text, numbers, `True`/`False`, `None` (empty) and `datetime.datetime` for dates (a `datetime.date` is stored at midnight; numpy numbers are converted).

### Form, control and recordset members

The code the VBA converter writes uses these; they work in any function.

| In Python | What it does |
|---|---|
| `form.record_source`, `filter`, `filter_on`, `order_by`, `order_by_on`, `caption`, `data_entry`, `dirty`, `bookmark` (also `me.<name> = v`) | Reads or sets the form's property. Setting `record_source` (a table, a query or SQL; empty for none), `order_by` (`"Name DESC, [Id]"`) or `filter` + `filter_on = True` reads the records again. `data_entry = True` shows only the records added since, `False` shows them all. `dirty = False` saves the record. `bookmark = rs.bookmark` moves the form to that record. |
| `form.new_record`, `form.open_args`, `form.name` | Read-only. `open_args` is always `None`: BaseCraft's OpenForm has no OpenArgs. |
| `form.recordset` | The form's records (with its sort, filter and Where Condition) as a recordset that starts on the form's current record and is tied to the form, as `Me.Recordset` in Access: `move_first/last/next/previous`, `find_first` and `bookmark = ...` move the form. |
| `form.recordset_clone` | The same records, but independent: moving it does not move the form. |
| `form.parent` (`me.parent`) | The form that shows this one in a subform control, as `Me.Parent` in Access: `me.parent.Total.requery()`. In the procedures of a form shown in a subform control, `me` is that subform. A form that is in no subform control raises an error. Read-only. |
| `form.MyProc(args)` (`me.parent.MyProc()`, `forms.F.MyProc(1)`) | Runs the procedure `MyProc` of that form's own module (`Form_F`) and gives its result. In that procedure `me` is that form. The form must be open. |
| a control named like a form member (`caption`, `filter`, `dirty`, `bookmark`, `record_source`, `recordset`...) | Reach it as `forms.F["caption"]` or `me["caption"]`: the attribute is the form's property. |
| `form.refresh()` | Shows the changes others made to the current record. |
| `ctl.requery()`, `ctl.set_focus()` | A control's actions. |
| `combo.row_source`, `list_count`, `list_index` | A combo or list box's rows source (read/write), number of rows (read-only) and the row of its value (`list_index = n` picks that row; `-1` none). |
| `combo.column(n, row=None)` | Column `n` (0 = the first, hidden ones included) of the selected row, or of row `row`; `None` when there is no such row. |
| `subform_ctl.form` | The form a subform control shows: `me.Lines.form.Qty.value`. As in Access, a subform is loaded before the form that holds it. |
| `rs.find_first(criteria)`, `rs.no_match`, `rs.bookmark` | Moves to the first record for which a filter expression such as `[Id] = 2` is true; `no_match` is `True` when there is none. |

Setting a name that is not a form property (`forms.F.foo = 1`) raises an error; it never creates an attribute.

### `docmd`: macro actions

`docmd.open_form("F", where_condition="[Id] = 3")` runs the macro action OpenForm. The action name is written in snake case (`open_form`, `run_sql`, `go_to_record`, `set_warnings`); `close` stands for CloseWindow. Keyword arguments use the action's argument names the same way (`where_condition`); positional arguments follow the order of the macro builder. A required argument left out raises `TypeError`.

The same rules as a macro apply, including `docmd.set_warnings(False)`, which lasts for the Python call that made it.

A few actions have a Python equivalent and are refused with a message that names it: `SetValue` (a control's `.value`), `SetTempVar` and `RemoveTempVar` (`tempvars`), `RunMacro` (`docmd.run_macro()`), `MessageBox` (`msgbox()`), `CancelEvent` (`docmd.cancel_event()`), and the macro-flow actions (`StopMacro`, `OnError`, `RunCode`...). The full list of actions is on [Macros and Events](Macros-and-Events).

**Dialog forms.** `docmd.open_form("F", window_mode="dialog")` opens the form as a dialog and the calling function **waits** until the dialog is closed. The dialog's own buttons run their Python events normally. When the dialog closes, the caller carries on and can read what the dialog left, for example in `tempvars`.

### Recordsets: `db`

```python
total = 0
for row in db.open_recordset("Commandes"):
    total += row["Montant"]
```

`db.open_recordset(source)` takes a table name, a saved query name, or SQL text starting with `SELECT`, `TRANSFORM` or `PARAMETERS` (then `params` supplies the parameters). Rows are read page by page, so large tables are fine.

| In Python | What it does |
|---|---|
| `for row in rs`, `len(rs)`, `rs.fields` | Walks the rows; `len(rs)` is the number of rows when the recordset was opened. |
| `row["Name"]`, `row.get("Name")`, `row.to_dict()` | Reads a row. |
| `row.update({"Name": value})`, `row.delete()` | Changes or deletes the row in the database. |
| `rs.add({"Name": value})` | Adds a record. |
| `rs.to_pandas()` | All rows as a `pandas.DataFrame`. |
| `rs.move_first()`, `move_last()`, `move_next()`, `move_previous()`, `rs.eof`, `rs.bof`, `rs.record_count`, `rs["Name"]` | A cursor as in Access DAO. `eof` is true after the last row. Independent of the `for` loop. |
| `rs.edit()`, `rs.add_new()`, then `rs["Name"] = v` and `rs.update()` or `rs.cancel_update()`; `rs.delete()` | Changes the current row, or adds one, in the DAO way. |
| `db.execute(sql, params=None)` | Runs an action query (INSERT, UPDATE, DELETE...) without confirmation and returns the number of records. A SELECT raises an error. |
| `q = db.query_def("Name")`, `q.parameters["p"] = v`, `q.open_recordset()` | A saved query and the values of its parameters, as `CurrentDb.QueryDefs("Name")` in Access. |

```python
rs = db.open_recordset("Commandes")
while not rs.eof:
    rs.edit()
    rs["Montant"] = rs["Montant"] * 2
    rs.update()
    rs.move_next()
```

Writes follow the rules of the interface: a required field, a validation rule or a read-only query refuses the change with the same message, as a Python error (`BaseCraftError`), and nothing is half-written.

> **Note:** Deleting rows with `row.delete()` inside a `for` loop is safe: the loop does not skip the rows that follow. Deleting with `db.execute("DELETE ...")` during the loop is not compensated, so the loop may skip rows. Collect first, or run the query after the loop.

## Your functions in expressions

A function exported by a module can be called anywhere BaseCraft evaluates an expression, with the same `=function(args)` syntax as events. Arguments may be fields, controls and other expressions: `=remise([Prix])`.

**Where it works**

- A calculated control on a form or report (Control Source `=remise([Prix])`), including aggregates over it (`=Sum(remise([Prix]))`), and report print preview and PDF export.
- Macro conditions (`If remise([TempVars]![p]) > 5`) and macro arguments.
- A control's *Validation Rule* (a criterion with an implicit subject, so write `<remise(200)`, not `remise([Prix])<100`) and its *Default Value*.

**Where it is refused.** Queries (SQL view and design grid), filters, and the Validation Rule and Default Value of tables and fields are computed by the data engine, which never runs Python. Using a function there gives the message "The Python function remise cannot be used here: queries, filters and table rules are computed by the data engine". Compute the value in a form or report instead, or fetch the rows with `db.open_recordset` inside a function.

**What you see**

- A function that is missing (removed, renamed, or the module not saved) gives `#Name?`; restoring it brings the value back without reopening the form.
- An error inside the function, or a result BaseCraft cannot show (a list, for example), gives `#Error` in the control.
- While content is disabled, nothing runs: a form or report shows `#Name?`, a macro stops as blocked, and the security bar appears. **Enable Content** recalculates open forms and reports.
- A call that lasts longer than 2 seconds darkens the window; **Ctrl+Break** then interrupts it, the control shows `#Error` and the form is usable again.

## Errors and Debug

When Python fails in an event, BaseCraft shows the **Python Error** box: the error type and message, `Module Calculs, line 3`, and the full traceback in a collapsible section. **Debug** opens the module in the editor with the cursor on that line. **End** closes the box. The event is cancelled when it can be.

A **RunCode** failure is the macro action's failure: handle it with *OnError*, or the Action Failed box appears, with **Debug** when the cause is a Python error.

## Converting macros to Python

In **Macro Design**, the **Convert Macros to Python** button (Tools group) turns the open macro into Python. See [Macros and Events](Macros-and-Events#convert-macros-to-python) for the steps and what is produced.

## VBA converted from Access

When you import an Access database, BaseCraft converts its VBA to Python: standard modules, class modules, and the code behind forms and reports. Nothing is run during the import, and the conversion is the same every time for the same VBA. A module or procedure never stops the import. What cannot be carried is reported. See [Importing from Access](Importing-from-Access).

**What is converted**

- Procedures: `Sub` and `Function` (with `Optional` arguments and default values), `Property Get/Let/Set`, `If`, `Select Case`, `For`, `For Each`, `Do`, `While`, `With`, arrays, `Const`, `Exit`.
- Event procedures of forms, reports and controls (`cmdOk_Click`, `Form_Open`...), wired as `[Event Procedure]`.
- `Me`, `Forms!F!Control`, `DoCmd` (to `docmd`; `DoCmd.RunSQL` becomes `db.execute(...)`), `CurrentDb` (`Execute`, `OpenRecordset`), `MsgBox` and `InputBox`.
- Recordsets: `OpenRecordset`, `MoveNext`, `EOF`, `AddNew`, `Edit`, `Update`, `FindFirst`, `rs!Field`.
- Error handling: `On Error Resume Next`, `On Error GoTo 0`, and the classic handler (`On Error GoTo ErrHandler ... Exit Sub ... ErrHandler:`), as `try` / `except` when the procedure has the classic shape. Other shapes get a TODO.
- Class modules (`Private` fields, properties, methods, `Class_Initialize`) as Python classes.
- User types (`Type ... End Type`), `Me.Parent`, `CurrentDb.QueryDefs("q")` with parameters, `TempVars`, `Screen.ActiveForm`, `Beep`, `Debug.Print`, and common functions (`Split`, `Join`, `UBound`, `LBound`, `InStrRev`, `Asc`, `Chr`, `Array`, `ReDim Preserve`).
- `Quit` and `Application.Quit` get a TODO on purpose: converted, they would close BaseCraft whenever a check that is not converted answers no.

**The original VBA is kept.** Each converted module keeps the original VBA text, hidden: it is not shown in the editor and does not run. Nothing is lost if the conversion has a TODO.

**`# TODO VBA (line n, reason): <VBA line>`.** When a line cannot be translated with certainty, BaseCraft does not guess. It writes the original line as a comment, with its line number in the original VBA and a reason, and the rest of the module still works. To finish by hand, search the module for `TODO VBA`. The import report gives the number of TODO per module.

| Reason | What it means |
|---|---|
| `unparsed` | BaseCraft did not understand the statement. |
| `unknownName` | The name is not a procedure, variable, constant or function BaseCraft knows (for example a procedure that lives in a library). |
| `unknownMember` | A property or method of a form, control or object that has no equivalent in BaseCraft. |
| `office` | Automation of Excel, Word or another Office program. |
| `createObject` | `CreateObject` or `GetObject`: BaseCraft cannot start other programs. |
| `shell` | `Shell`, `Environ`, `WScript` or another call to the operating system. |
| `files` | Reading or writing a file (`Open`, `Print #`, `Dir`, `Kill`...): Python in BaseCraft cannot reach your disk. |
| `declare` | A `Declare` of a Windows API function. |
| `byRef` | An argument passed `ByRef` that the procedure changes: a Python function cannot change its caller's variable. |
| `onErrorGoto` | An `On Error GoTo` that is not the classic handler shape. |
| `goto` | `GoTo` or `GoSub`. |
| `eventArg` | An event argument (`Cancel`, `KeyAscii`...) that BaseCraft's event does not give. |
| `implements` | `Implements` another class. |
| `withEvents` | A `WithEvents` variable. |
| `userType` | A user-defined type with a field that has no certain initial value. |
| `terminate` | `Class_Terminate`: Python has no moment when an object ends that is as certain. |
| `approx` | A translation that is close but not identical. |

**`basecraft.vba`.** The converted code starts with `from basecraft import vba` and uses it to keep VBA's behaviour: `None` is Null, `vba.EMPTY` is Empty, and operators go through helpers such as `vba.add` so that `Null + 1` is Null and `"1" + 2` is 3 as in Access. Text is compared without regard to case when the module says `Option Compare Database` or `Option Compare Text`, and exactly when it says `Option Compare Binary` or has no `Option Compare` line. The module also has the built-ins converted code calls (`vba.Nz`, `vba.IIf`, `vba.IsNull`, `vba.Left`, `vba.Mid`, `vba.InStr`, `vba.Val`, `vba.DLookup`...). You can use them in your own code.

**Modules imported by an older BaseCraft (0.6.0)** were kept as commented VBA. Open such a module and click **Convert VBA to Python** (module editor ribbon, or the Navigation Pane's menu on the module). BaseCraft asks for confirmation and replaces the comments with Python; Ctrl+Z in the editor undoes it. The command only works on a module you have not edited since the import.

## Autocomplete

In the module editor, typing `forms.`, `forms["`, `reports.`, `reports["` offers your forms and reports; after `forms.Name.` it offers the form's controls and methods. `docmd.` offers the macro actions, and the quoted name in `db.open_recordset("` and `docmd.run_macro("` offers your tables, queries and macros. `app.` and `tempvars.` offer their members.

This is not general Python completion: names from your own code and the standard library are not suggested.

## What Python cannot do

Python in BaseCraft is a closed room:

- **No files.** It cannot read or write anything on your disk.
- **No network.** Any attempt to reach a web address fails with an error line.
- **No programs.** It cannot start other programs or reach the system.

It can use only what BaseCraft hands it: your modules, the standard library, numpy, pandas, `msgbox`, `inputbox`, and the BaseCraft objects described above (`forms`, `db`, `docmd`...), which follow the same rules as the interface.

## When content is disabled

Like macros, Python code is disabled in a database you have just opened until you click **Enable Content** in the security bar (or the file sits in a trusted folder). While content is disabled, nothing you wrote runs: not a module, not a line typed in the Immediate window. You can still open and edit modules. Clicking **Enable Content** is enough; you do not need to reopen the database.

A database with no active content at all lets you run code in the Immediate window freely.

Macros, modules and event code brought by an import are received, not written by you. Unless the database sits in a trusted folder, the security bar appears as soon as the import ends, and nothing of it runs until you click **Enable Content**.

## Runtime mode

A database opened in runtime mode (see [Runtime Mode](Runtime-Mode)) keeps modules, events and Python functions in expressions working. It has no module editor, no Immediate window, no builders and no **View Code**. A Python error shows its box without **Debug**.

## Size and memory

Python is loaded only when needed, so BaseCraft starts as fast as before. Loading Python's core adds about 130 MB of memory to the window; importing pandas adds about 150 MB more (measured upper bounds). When a database with modules is opened and content is enabled, BaseCraft prepares Python in the background a couple of seconds after opening, so that the first call is quick.

See also: [Macros and Events](Macros-and-Events), [Importing from Access](Importing-from-Access), [Expressions](Expressions), [Forms](Forms), [Reports](Reports), [Security and Trusted Folders](Security-and-Trusted-Folders), [Runtime Mode](Runtime-Mode).
