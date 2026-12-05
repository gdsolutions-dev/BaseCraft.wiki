A guided tour of the BaseCraft window: the File screen, the ribbon, the Navigation Pane, document tabs, the status bar and the Property Sheet.

## The window at a glance

From top to bottom and left to right, the window holds:

- the **Quick Access Toolbar** and the **ribbon** (tabs of commands) at the top;
- the **Navigation Pane** on the left, listing the objects of your database;
- the **document area** in the middle, where open tables, queries, forms, reports and macros appear, one tab each;
- the **status bar** at the bottom, with the current view and the view buttons.

![BaseCraft window](https://raw.githubusercontent.com/gdsolutions-dev/BaseCraft/main/docs/images/screenshot.png)

## The File screen (Backstage)

Click **File** at the left of the ribbon tabs. The File screen covers the window. Press Esc or the back arrow to return.

| Item | What it does |
|---|---|
| **Recent** | Lists the databases you opened lately. Click one to open it. |
| **New** | Creates a new `.basecraft` database. You choose its name and folder. |
| **Open** | Opens an existing database. |
| **Save As** | Save a database under another name (**Save Database As**), make a **Back Up Database** copy, **Save for runtime (*.basecraftr)**, or save the selected object under a new name (**Save Object As**). |
| **Compact and Repair** | Rebuilds the file to shrink it and fix problems. |
| **Close** | Closes the database. |
| **Options** | Opens the options. See [Options](Options). |
| **About** | Shows the version, the licence and the components BaseCraft is built on. |

> **Note:** In [Runtime mode](Runtime-Mode), **New**, **Save As** and **Compact and Repair** are not offered.

## The ribbon

The ribbon has **tabs**, each tab has **groups**, and each group has **commands**. Hover a command to see its ScreenTip.

### Standing tabs

| Tab | What you find |
|---|---|
| **Home** | **Views**, **Clipboard**, **Sort & Filter**, **Records** (New, Save, Delete, Totals, Spelling), **Find** (Find, Replace, Go To, Select), **Text Formatting**, **Zoom**. |
| **Create** | New objects: **Tables** (Table, Table Design), **Queries** (Query Wizard, Query Design, SQL Query), **Forms** (Form, Form Design, Blank Form, Form Wizard, Navigation, More Forms), **Reports** (Report, Report Design, Blank Report, Report Wizard, Labels), **Macros & Code** (Macro, Module, Python Editor). |
| **External Data** | **Import & Link** (Excel, Text File, XML File, Access, SQL Server, PostgreSQL, ODBC Database, linked tables, Saved Imports, Linked Table Manager) and **Export** (Excel, Text File, PDF, XML File, More). |
| **Database Tools** | **Tools** (Compact and Repair Database), **Macro** (Python Editor, Run Macro), **Relationships**, **Analyze** (Database Documenter, Analyze Performance...), **Move Data** (Split Database, To a Server). |
| **Help** | Help, Contact Support, Feedback, Show Training, What's New. |

### Contextual tabs

Some tabs appear only when you work on an object. They show up to the right of the standing tabs.

| Tab | Appears with |
|---|---|
| **Table Design** | A table in Design view |
| **Table Fields** | A table in Datasheet view |
| **Relationship Design** | The Relationships window |
| **Query Design** | A query in Design view |
| **Form Design**, **Arrange**, **Format**, **Page Setup** | A form or report in Design view or Layout view |
| **Report Design** | A report in Design view |
| **Print Preview** | A report in Print Preview |
| **Macro Design** | A macro in the Macro Designer |
| **Module** | A Python module in its editor |

You can show or hide tabs, reorder them and create your own tabs and groups: see **Customize Ribbon** in [Options](Options).

### Quick Access Toolbar

The small toolbar above the ribbon holds commands you use often, such as Save, Undo and Redo. Right-click any command and choose **Add to Quick Access Toolbar**, or use **Quick Access Toolbar** in File › Options.

## The Navigation Pane

The Navigation Pane lists the objects of the open database: tables, queries, forms, reports, macros and modules. Press **F11** to hide or show it.

- **Open** an object with a double-click (or a single click, if you chose it in Navigation Options). Press Enter on the selected object to open it too.
- **Right-click** an object for its menu: **Open**, **Design View**, **Rename**, **Delete**, **Import**, **Export** and more.
- Press **F2** to rename the selected object.
- Type in the search box (**Search...**) at the top to filter the list.

### Categories and groups

Click the pane's title bar to open a menu. Under **Navigate To Category**, choose how objects are grouped:

| Category | What it shows |
|---|---|
| **Custom** | Your own groups. |
| **Object Type** | One group per kind: Tables, Queries, Forms, Reports, Macros, Modules. |
| **Tables and Related Views** | One group per table, with the objects that depend on it. Objects that depend on no table are in **Unrelated Objects**. |
| **Created Date**, **Modified Date** | Today, Yesterday, Last Week, Two Weeks Ago, Three Weeks Ago, Last Month, Older. |

Under **Filter By Group**, pick one group to show only it, or **All Access Objects** to show everything. The choice is kept for the next time you open the database. Click a group heading to collapse or expand it.

### The background menu

Right-click an empty part of the pane:

- **Category**: the same choice as the title bar menu.
- **Sort By**: **Sort Ascending** or **Sort Descending**, then **Name**, **Type**, **Created Date** or **Modified Date**. **Remove Automatic Sorts** returns to the default order.
- **View By**: **Details**, **Icon** or **List**.
- **Show All Groups**, **Paste**, **Navigation Options...** and **Search Bar**.

### Navigation Options

Open **Navigation Options...** from the background menu, or from File › Options › Current Database. The dialog has two parts.

**Grouping Options**

- Click a category to see its groups. Untick a group to hide it from the pane. You cannot hide the last visible group.
- For **Custom** categories you can add, rename and delete categories and groups, and move a category up or down.
- Names must be unique among categories, and among the groups of a category.

**Display Options**

- **Show Hidden Objects**: shows hidden objects, dimmed.
- **Show System Objects**: not available yet.
- **Show Search Bar**.
- **Open Objects with**: **Single-click** or **Double-click**.

The options are saved in the database file, so each database has its own.

### Custom groups

1. Open **Navigation Options...** and add a custom category, then add groups to it.
2. Pick the category in the title bar menu.
3. Right-click an object, choose **Add to Group**, then a group, or **New Group** to create one on the spot.

Objects you have not placed fall into **Unassigned Objects**. An object can be in several groups. In a custom group:

- **Delete** removes the object from that group only. The object itself stays.
- **Hide in this Group** hides the object in that group only. With **Show Hidden Objects** on, it appears dimmed and its menu offers **Unhide in this Group**.

### Hidden objects

Right-click an object, choose **Properties**, and tick **Hidden** to hide it from every category. Show it again with **Show Hidden Objects**, or untick **Hidden**.

### Read-only databases and Runtime

- On a **read-only** database, your category, filter, sort and View By changes last for the session only. Navigation Options and group edits are refused.
- In [Runtime mode](Runtime-Mode), there is no **Tables and Related Views** category, and the background menu has no **Paste** or **Navigation Options...**.

### Limits

- You cannot drag an object into a group: use **Add to Group**.
- The navigation groups of an Access file are not imported.
- Two workstations on the same shared database read the options when they open it. There is no live sync: the last save wins.

## Document tabs and overlapping windows

Each open object appears in its own **tab** above the document area. A tab shows the object's name. When it has unsaved changes, the tab says so. Click the close button of a tab, or press **Ctrl+F4**, to close the object. BaseCraft asks before closing an object with unsaved changes.

If you prefer separate windows, choose **Overlapping Windows** instead of **Tabbed Documents** under File › Options › Current Database. The **Home** tab then shows a **Window** group (**Size to Fit Form**, **Switch Windows**). The change takes effect the next time you open the database.

## Design view and run views

Most objects have two ways to look at them:

- a **run** view, where you use the object (enter data, read a report);
- a **Design view**, where you change its structure.

Switch with the **Views** group on **Home**, or with the buttons at the right of the status bar.

| Object | Views |
|---|---|
| Table | **Datasheet View**, **Design View** |
| Query | **Datasheet View**, **SQL View**, **Design View** |
| Form | **Form View**, **Datasheet View**, **Layout View**, **Design View** |
| Report | **Report View**, **Print Preview**, **Layout View**, **Design View** |
| Macro, Module | **Design View** only |

See [Layout View](Layout-View) for the form and report layout mode.

## The status bar

The status bar sits at the bottom. On the left it shows **Ready**, or the name of the current view (for example **Design View**). Short messages appear next to it for a few seconds. On the right, one button per available view lets you switch quickly.

## Banners

Messages can appear above the document area. Common ones:

- a **read-only** notice, when another person has the database open for editing (with **Take over** when the lock looks stale);
- a **security warning** with **Enable Content**, when macros or action queries are disabled (see [Security and Trusted Folders](Security-and-Trusted-Folders));
- a warning when the database is on a network share or in a synced folder.

## The Property Sheet

The Property Sheet lists the properties of the selected object, section or control in a form or report, and of fields in Table Design. Press **F4** or use **Property Sheet** on the design ribbon tab to show or hide it. Its font size can be changed under **Object Designers** in [Options](Options).

## Light and dark

BaseCraft follows your system's light or dark setting by default. To force one, use File › Options › General › **Theme**: **System theme**, **Light** or **Dark**. For the colours of your forms and reports, see [Themes](Themes).

## Interface language

BaseCraft is available in 11 languages: English, French, Spanish, German, Italian, Portuguese, Dutch, Polish, Japanese, Chinese and Korean. Choose it in File › Options › General › **Interface language**, or leave **System language**. See [Options](Options). Expressions can be shown in French or English (see [Expressions](Expressions)).

## Interface zoom

Use **Interface zoom (%)** in the general options, or Ctrl++ and Ctrl+- (Ctrl+0 resets), or Ctrl with the mouse wheel.

See also: [Getting Started](Getting-Started), [Options](Options), [Keyboard Shortcuts](Keyboard-Shortcuts), [Layout View](Layout-View), [Runtime Mode](Runtime-Mode).
