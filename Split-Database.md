Split a database into a data file and a front-end, so several people can enter data in the same tables at the same time.

## What Split Database does

**Database Tools › Split Database** moves the tables of the open database to a new data file and turns the open database into a **front-end** that links to those tables. A backup copy of the original is made first.

- The data file is named `<name>_data.basecraft` by default (you can choose another name or folder). The wizard is called *Database Splitter*.
- The front-end keeps your forms, reports, queries, macros and modules.
- Put the data file on a shared folder and give each workstation its own copy of the front-end.

## Split a database

1. Open the database you want to split.
2. Choose **Database Tools › Split Database**.
3. Choose the name and folder of the data file. Prefer a shared folder on a Windows server or PC.
4. Click **Split Database**.
5. When it finishes, BaseCraft shows the path of the data file and of the backup copy.

> **Note:** A database with no local table cannot be split ("This database contains no local table to move"). The data file cannot be the open database itself.

## Set up a shared data file

Follow these rules for a reliable shared setup.

1. **Windows workstations on a Windows share only.** This is the only supported setup. On the Windows server (or PC) that holds the data file, turn off opportunistic locks and leasing once. Run this in PowerShell as administrator, as for Access databases on a share:

   ```powershell
   Set-SmbServerConfiguration -EnableOplocks $false -EnableLeasing $false
   ```

2. **Use UNC paths** (`\\server\share\Sales_data.basecraft`), not mapped drive letters, which differ from one PC to another.
3. **No synchronized folder** (OneDrive, Dropbox, Google Drive and similar). Sync tools copy half-written files, so a data file there opens read-only.
4. **Size:** 10 to 20 workstations on a local network.
5. **Same release everywhere.** Every workstation must run a BaseCraft release that supports the shared data file, or a later one. An older release has no write-conflict check.
6. **Give each workstation its own copy of the front-end**, on its own disk or as its own file on the share.

> **Note:** The support matrix above comes from a concurrent-write test run on one PC over a virtual network. Validation on two real machines is still pending.

### What is not supported

- **Samba shares** (a NAS, a Linux server).
- **Linux and macOS workstations** open a data file on a network share **read-only**, because their SMB client cannot take SQLite's write lock.

If you need Linux or macOS users to write, or more than about 20 users, [move the data to a server](Move-to-Server) instead.

## Working with others in the same data file

- Entering data, forms, queries and reports work while others are connected.
- **Record locking** defaults to **No locks**, as Access does. When two people change the same record, the second save shows the **Write Conflict** dialog with **Save Record**, **Copy to Clipboard** and **Drop Changes**.
- **Workstation options** are in **File › Options › Client Settings › Advanced**: **Default open mode** (Shared or Exclusive), **Refresh interval (sec)** (60 by default), **Number of update retries** and **Update retry interval (msec)**.

### Structure changes need the data file to yourself

Adding a field, creating a relationship or running Compact and Repair needs exclusive use of the data file.

1. Ask the other users to close their front-ends.
2. Open the **data file itself**, not a front-end.
3. Make the change.

While others are connected, BaseCraft names them and refuses the change ("The structure cannot be changed: the data file is in use by …").

## One front-end per workstation

The full application opens a front-end in place, with its exclusive lock. Two people who open the same front-end file get it the usual way: the second one reads only, and its links to the data file are read-only too. Give each person their own copy.

A [runtime](Runtime-Mode) front-end (`.basecraftr`) is different: BaseCraft opens it from a local copy in the user data folder and copies it again when the original changes. Republish the front-end on the share and each workstation takes the new version at its next opening.

## See also

[Linked Tables](Linked-Tables) · [Runtime Mode](Runtime-Mode) · [Move to Server](Move-to-Server) · [Security and Trusted Folders](Security-and-Trusted-Folders) · [Troubleshooting](Troubleshooting)
