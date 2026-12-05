File › Options holds the settings of BaseCraft: some belong to your computer, some to the open database.

## Open the options

1. Click **File**.
2. Click **Options**.
3. Pick a section in the list on the left.

The sections are: **General**, **Current Database**, **Datasheet**, **Object Designers**, **Client Settings**, **Quick Access Toolbar**, **Customize Ribbon** and **Trust Center**.

> **Note:** Settings take effect at once, except those marked in **Current Database**, which apply the next time the database is opened. **Current Database** and **Object Designers** appear only when a database is open and BaseCraft is not in [Runtime mode](Runtime-Mode).

## General

General options for working with BaseCraft.

**User Interface Options**

| Option | What it does |
|---|---|
| **Interface language** | **System language**, or one of English, Français, Español, Deutsch, Italiano, Português, Nederlands, Polski, 日本語, 简体中文, 한국어. |
| **Theme** | **System theme**, **Light** or **Dark**. |
| **Interface zoom (%)** | Zooms the whole interface (25 to 300). **Reset zoom** returns to 100. |
| **Print Preview zoom** | **Fit to window** or **100%**. |
| **ScreenTip style** | **Show ScreenTips** or **Don't show ScreenTips**. |
| **Show shortcut keys in ScreenTips** | Adds the key to the tip when a command has one. |

**Creating databases**

| Option | What it does |
|---|---|
| **Sort order for new databases** | The text sort order of new databases: **General – Legacy**, **General** or **Spanish – Traditional**. |
| **Default database folder** | The folder offered when you create or open a database. Use **Browse…** to pick it. |

## Current Database

Options for the open database. They are stored in the database file.

**Application Options**

| Option | What it does |
|---|---|
| **Application Title** | The title shown in the window. |
| **Application Icon**, **Browse…**, **Remove Icon** | The icon of the application window. |
| **Use as Form and Report Icon** | Uses that icon for forms and reports too. |
| **Display Form** | The form shown when the database opens. **(none)** shows no form. |
| **Display Navigation Pane** | Shows or hides the Navigation Pane at opening. |
| **Ribbon** | **Full** or **Simplified**. |
| **Open in run mode** | Hides the Navigation Pane and Design view. Hold Shift while opening the database to bypass it. |
| **Compact on Close** | Compacts the database each time it closes. |
| **Front-end application** | Marks the file as a front-end whose local tables are for reference only. |
| **Shared data file** | Marks the file as a data file opened in shared mode by several workstations. |
| **Enable design changes for tables in Datasheet view** | Allows the **Table Fields** tab in datasheets. |
| **Sort order of this database** | The sort order, applied by the next **Compact and Repair**. |
| **Check for truncated number fields** | Warns when a number field is too small for its data. |

**Document Window Options**

- **Overlapping Windows** or **Tabbed Documents**.
- **Display Document Tabs**.
- **Display Status Bar**.

**Ribbon and Toolbar Options**

- **Allow Full Menus**.
- **Allow Default Shortcut Menus**.
- **Use Special Keys**: when on, F11 shows or hides the Navigation Pane and Ctrl+G opens the Immediate window.

**Navigation**: opens **Navigation Options...** (see [Interface Tour](Interface-Tour)).

**Name AutoCorrect Options**

- **Track name AutoCorrect info**
- **Perform name AutoCorrect**
- **Log name AutoCorrect changes**

**Filter lookup options**

- **Show list of values in**: **Local indexed fields** and **Local nonindexed fields**.
- **Don't display lists where more than this number of records read**.

> **Note:** For a database to open as an application, see [Runtime Mode](Runtime-Mode): set the title, the **Display Form** and clear **Display Navigation Pane**.

## Datasheet

The default look of datasheets.

| Option | What it does |
|---|---|
| **Default gridlines showing** | **Horizontal** and **Vertical** gridlines. |
| **Default column width** | Width of new columns. |
| **Default cell effect** | **Flat**, **Raised** or **Sunken**. |
| **Default font** | **Size**, **Weight** (Thin to Heavy), **Underline** and **Italic**. |

See [Datasheet](Datasheet).

## Object Designers

Default settings for creating objects.

| Option | What it does |
|---|---|
| **Property Sheet font size** | Font size of the Property Sheet. |
| **Default field type** | The type given to a new field. |
| **Default text field size** | Default size of Short Text fields. |
| **Default number field size** | Default size of Number fields. |
| **AutoIndex on Import/Create** | Field-name endings that get an index automatically. |
| **Show Property Update Options buttons** | Shows the button that offers to update other objects after a property change. |
| **Show table names** | Query design: shows the Table row. |
| **Output all fields** | Query design: new queries show all fields. |
| **Enable AutoJoin** | Query design: joins related tables when you add them. |
| **Query design font** | **Font** and **Size** of the query grid. |
| **Selection behavior** | Form and report design: **Partially enclosed** or **Fully enclosed** selects controls touched or contained by your selection rectangle. |
| **Form template**, **Report template** | Name of a form or report whose properties new forms and reports copy. |
| **Error checking** | Turns on the checks for labels, invalid control properties, common report errors and shortcut keys, and sets the **Error indicator color**. |

## Client Settings

Behaviour of data entry and of the workstation.

**Editing**

| Option | What it does |
|---|---|
| **Move after enter** | **Don't move**, **Next field** or **Next record**. |
| **Behavior entering field** | **Select entire field**, **Go to start of field** or **Go to end of field**. |
| **Arrow key behavior** | **Next field** or **Next character**. |
| **Arrow keys navigate to records in continuous forms** | **None**, **Up/Down** or **Left/Right**. |
| **Cursor stops at first/last field** | The cursor does not wrap to another record. |
| **Default find/replace behavior** | **Fast search**, **General search** or **Start of field search**. |
| **Confirm** | Ask before **Record changes**, **Document deletions** and **Action queries**. |

**Display**: **Show this number of Recent Databases**.

**Printing**: **Left margin**, **Right margin**, **Top margin**, **Bottom margin** (default page margins for new reports).

**General**: **Use four-digit year formatting**, for **This database** or **All databases**.

**Advanced**

| Option | What it does |
|---|---|
| **Open last used database when BaseCraft starts** | Reopens your last database at startup. |
| **Default open mode** | **Shared** or **Exclusive**. |
| **Default record locking** | **No locks**. The other choices are not available yet. |
| **Refresh interval (sec)** | How often shared data is refreshed. |
| **Number of update retries**, **Update retry interval (msec)** | How BaseCraft retries a write that meets a conflict. |

See [Split Database](Split-Database) and [PostgreSQL](PostgreSQL).

## Quick Access Toolbar

Customize the toolbar above the ribbon tabs. Pick a command in **Choose a command**, then **Add**. Use **Remove**, **Move up** and **Move down** to adjust **Commands on the toolbar**. **Reset** restores the default.

## Customize Ribbon

Show or hide **Ribbon tabs**, change their order, rename tabs and groups, and create a **New tab** and a **New group**. A custom group can hold any command, on any tab. **Tool Tabs** (the contextual tabs) show only with their object.

## Trust Center

Where this computer trusts the active content of a database (macros, action queries, pass-through queries).

- **Trusted locations**: folders set by an administrator in a system file (BaseCraft only reads that file), and your own, added with **Add new location...** and removed with **Remove**. Tick **Subfolders of this location are also trusted** to include subfolders.
- **Approvals**: the number of approvals you gave with **Enable Content**. **Remove all approvals** clears them.
- **Allow trusted locations on my network (not recommended)**.

See [Security and Trusted Folders](Security-and-Trusted-Folders).

See also: [Interface Tour](Interface-Tour), [Keyboard Shortcuts](Keyboard-Shortcuts), [Security and Trusted Folders](Security-and-Trusted-Folders), [Runtime Mode](Runtime-Mode).
