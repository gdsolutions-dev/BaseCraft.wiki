Answers to common problems: warnings at install, files that open read-only, disabled macros, server connections and more.

## Installing and starting

### Windows SmartScreen warns me when I run the installer

The Windows builds are signed by SARL IN SET. Because the certificate is new, SmartScreen may still warn you for a while. Choose **More info**, then **Run anyway**.

### macOS shows a warning

The macOS (Apple silicon) builds are signed and notarized by Apple and should open without a warning. If you see one, download the file again from the [Releases page](https://github.com/gdsolutions-dev/BaseCraft/releases).

### Which Linux file do I use?

Use the `.deb` (`sudo apt install ./BaseCraft-x.y.z-linux-amd64.deb`), the `.AppImage` (make it executable, then run it) or the `.tar.gz`. ARM64 builds exist too but are **not tested on an ARM machine yet**: report any problem in the project's issues. See [Installation](Installation).

## A file opens read-only

Look at the bar under the ribbon. It tells you why.

| Message | Cause and fix |
|---|---|
| Read-only: this database is open for editing by *user* on *host*. | Another session holds the write lock. Ask that user to close it. See [Security and Trusted Folders](Security-and-Trusted-Folders#write-lock-and-read-only-second-user). |
| Read-only: this database is locked, but the lock cannot be read. | The lock file is damaged. If the holder is gone, click **Take over**. |
| ... The lock no longer seems to be in use. | The other session crashed. Click **Take over**. |
| This database was not closed properly and must be recovered before it can be viewed. | A crash left unfinished work. Click **Take over** to repair it. |
| Read-only: the file cannot be modified. | The file or its folder is read-only in the operating system (permissions or a read-only drive). |
| The write lock was lost: editing is disabled. | BaseCraft could no longer keep its lock on the file (for example a network problem). Close and reopen the base. |
| Opened read-only: this data file is in use by *users*. | You asked for exclusive mode while others are connected. |
| Opened read-only: a shared data file cannot be used in a synchronized folder... | See the next section. |
| Opened read-only: shared mode on a network drive is not supported on this system. | You opened a shared data file from Linux or macOS. See [Split Database](Split-Database). |
| This database must be upgraded, which is impossible while it is read-only. | Open it once with write access (a single user, not read-only) to upgrade it. |

## Synced folders (OneDrive, Dropbox, Google Drive, iCloud)

Sync tools copy half-written files, which can damage a database. BaseCraft warns "This database is in a synced folder. Syncing during a write can damage it." A shared data file there opens read-only. Move the file to a local folder (and back it up with the sync tool if you want, using **File › Save As › Back Up Database**), or move the data to a [server](Move-to-Server).

## Network shares

- A single-user database on a share shows a warning: a disconnection during a write can damage it. Keep it on a local disk if you can.
- **Samba shares (a NAS, a Linux server) are not supported** for a shared data file. Linux and macOS workstations open a shared data file read-only.
- If you see "The data file could not be read correctly", have the share checked (opportunistic locks off) or run **Compact and Repair** from a workstation that has the file open alone.
- "The data file is busy on another workstation. Try again in a moment." means a short conflict: retry.
- Use UNC paths (`\\server\share\file`) rather than mapped drive letters.

For several users, the [Split Database](Split-Database) setup needs a Windows share with opportunistic locks and leasing turned off. A [server](Move-to-Server) avoids these limits.

## Macros and action queries do not run

They are disabled until you click **Enable Content** in the security bar, or the file is in a trusted folder. See [Security and Trusted Folders](Security-and-Trusted-Folders). Related messages:

- "This operation is blocked: the database's content is not enabled. Click "Enable Content" in the security bar."
- "The action *x* is blocked: the content of this database is not enabled. Click "Enable Content" in the security bar." (a macro action)
- A pass-through query with **Returns Records = No** is an action and follows the same rule.

If you changed a macro, a module or an event in an approved file, **Enable Content** is asked again: any change to active content asks again.

## Server connections

| Message or symptom | What to do |
|---|---|
| Cannot reach the server *x*. Check the server name, the port and the network. | Check the name, port, firewall and network. For a SQL Server named instance, type `host\instance` and allow UDP 1434 (SQL Server Browser). |
| This workstation does not trust the certificate of the server *x*. | Install the certificate of the server's authority in the system store. If you trust the network, choose **Encrypted, certificate not checked** (PostgreSQL) or **Encrypted, trust the server certificate** (SQL Server) in the Linked Table Manager. |
| Wrong user name or password. | Enter your own login again. |
| The server runs a version BaseCraft does not support. | PostgreSQL 14 or later, or SQL Server 2016 or later, is required. |
| This login's password has expired on the server. | Change it with the server's administration tool, then reconnect. |
| The server did not answer within the time set. | Raise **Query timeout (sec)** in the Linked Table Manager, or **ODBC Timeout** on a pass-through query. |
| *x* cannot run on a PostgreSQL / SQL Server source: BaseCraft cannot translate it for that server. | Use a function from the [closed list](PostgreSQL#closed-list-of-functions), or write a [pass-through query](PostgreSQL#pass-through-queries). |
| A table opens read-only. | It has no primary key (or is a view). Add a primary key on the server. |
| The connection to the server was lost while saving; it is not known whether the save went through. | Choose **Home › Refresh** to see whether the record was stored before trying again. |
| The server refused the operation: ... | The server's own message. A duplicate key or a missing parent record, for example. |
| Windows or Microsoft Entra login to SQL Server | Not supported. Use a SQL Server login. See [SQL Server](SQL-Server). |

Linked Table Manager states help too: *Login required*, *Server unreachable*, *Certificate not trusted*, *Server version not supported*, *Password expired*.

### Linux: the password is asked at each session

On Linux without a keyring (no GNOME Keyring or KWallet), BaseCraft never stores a password in a weaker form. **Remember the password on this workstation** is disabled and you are asked at each session. Install and unlock a keyring to enable it.

### Passwords are asked again

A remembered password belongs to the link's encryption mode: changing the mode asks again. A pass-through query in a file you have not trusted also asks the password. See [PostgreSQL](PostgreSQL#security-and-trust).

## Split database and shared files

- "The structure cannot be changed: the data file is in use by …": ask those users to close, then open the data file itself and retry.
- "The copy cannot replace the open database. Choose another name or folder." (Save As): choose a different file.
- "This file is open by another user or another BaseCraft window: it cannot be replaced. Choose another name."
- "The linked table's file cannot be found": give the new location in the **Linked Table Manager** (**Change Source…**).
- "The linked file … is open by another user or another BaseCraft window: its linked tables stay read-only."
- A linked file saved by an earlier BaseCraft version: open it once with BaseCraft to upgrade it.

## Opening files from other versions

- "This database was created by a newer version of BaseCraft. Update BaseCraft to open it."
- "This database was saved by an earlier version of BaseCraft. Open it once with BaseCraft (the full application) to upgrade it." (for a runtime file)
- "This file is not a BaseCraft database."
- "This database is open in runtime mode: it cannot be designed." Open the original `.basecraft` file. See [Runtime Mode](Runtime-Mode).

## Compact and Repair and Save As problems

- "The copy of the database failed the integrity check: it was deleted. The original file was not changed."
- "Copying the database failed; the original file was not changed." Often a full disk or a permission problem.
- "The database was compacted but could not be reopened; it was closed." Open it again; a backup was made before compacting.

## Imports

- "ODBC import is not available on this computer ... On Linux and macOS, install unixODBC."
- "The file is larger than 2 GB: it cannot be imported."
- For Access files, see [Importing from Access](Importing-from-Access).

## Excel or Power BI cannot read my file

See [Power Query](Power-Query): install a SQLite ODBC driver with the same bitness as Excel, and add `ReadOnly=1;` if BaseCraft has the file open.

## Other

- "The database engine stopped unexpectedly. Try the operation again."
- "An unexpected error occurred: …": note the message and report it in the project's issues.

## See also

[Security and Trusted Folders](Security-and-Trusted-Folders) · [Split Database](Split-Database) · [PostgreSQL](PostgreSQL) · [SQL Server](SQL-Server) · [Installation](Installation) · [Getting Started](Getting-Started)
