How BaseCraft keeps a received file harmless, and how it protects your data from crashes, second users and risky locations.

## Enable Content

Macros, modules, action queries, pass-through queries and the event procedures of forms and reports are **active content**. When you open a database that has some, BaseCraft **disables** it and shows a security bar:

> Security warning: some active content of this database (macros, action queries, pass-through queries) has been disabled.

Choose one of these:

- Click **Enable Content** in the bar. BaseCraft remembers your approval for this exact content.
- Open the file from a **trusted folder** (see below).

While content is disabled, an operation that needs it is refused with "This operation is blocked: the database's content is not enabled. Click "Enable Content" in the security bar." and the bar comes back if you had dismissed it. A pass-through query that returns records still opens; see [PostgreSQL](PostgreSQL#security-and-trust).

Details to know:

- Your approval is tied to the file and to a fingerprint of its active content. **Any change to that content, here or by another tool, asks again.**
- Authoring active content yourself in a file that shows no security bar approves the file from then on.
- Approvals are stored per user in `trust.json` in BaseCraft's user data folder. **File › Options › Trust Center › Remove all approvals** deletes them.

## Trusted folders

### Set by an administrator

An administrator lists trusted folders in a system file that BaseCraft only reads. The file is read at each opening:

| System | File |
|---|---|
| Windows | `%ProgramData%\BaseCraft\trust.json` |
| macOS | `/Library/Application Support/BaseCraft/trust.json` |
| Linux | `/etc/basecraft/trust.json` |

```json
{ "trustedFolders": [{ "path": "D:\\Bases\\Accounts", "subfolders": true }] }
```

- `path` must be absolute. Relative paths are ignored.
- `subfolders: true` also trusts the folders below it.
- A missing or invalid file means no trusted folder.

> **Note:** Create the folder that holds this file with write permission for administrators only. Otherwise any user could trust their own folders.

### Set by the user

**File › Options › Trust Center** lists the administrator's locations (marked "administrator", read-only) and lets each user add their own with **Add new location...** and **Remove**. Each can include subfolders.

- Only absolute local paths are accepted.
- **Allow trusted locations on my network (not recommended)** must be ticked before a network location counts.

## Write lock and read-only second user

Only one BaseCraft session can write to a `.basecraft` file at a time.

- The writer creates a lock file named `<file>.lock` beside the database and refreshes it every 10 seconds (heartbeat).
- A second user (or a second window) opens the file **read-only** and sees: "Read-only: this database is open for editing by *user* on *host*."
- A lock that has not changed for 30 seconds counts as abandoned (for example after a crash). The bar then offers **Take over**.
- If the lock cannot be read: "Read-only: this database is locked, but the lock cannot be read." If the holder closes the base: "Read-only: the database is no longer open for editing by another user."
- If a session loses its lock: "The write lock was lost: editing is disabled."
- "Read-only: the file cannot be modified." means the file or folder is read-only at the operating system level.

A shared data file ([Split Database](Split-Database)) is the exception: several workstations write to it at once, each through its own front-end.

## Network shares and synced folders

BaseCraft checks where the file is.

- **Network share** (a UNC path, a mapped network drive, or a network mount on Linux and macOS): a warning bar says "This database is on a network share. A disconnection during a write can damage it." This warning is not shown for a shared data file, whose purpose is the network.
- **Synchronized folder** (OneDrive, Dropbox, Google Drive, iCloud Drive): "This database is in a synced folder. Syncing during a write can damage it." A shared data file in such a folder opens read-only: "a shared data file cannot be used in a synchronized folder (OneDrive, Dropbox…). Put it on a network drive, or move to a server."
- On Linux and macOS, a shared data file on a network drive opens read-only: "shared mode on a network drive is not supported on this system. Use a Windows workstation, or move to a server."

For data used by several people, prefer a [server](Move-to-Server).

## Crash safety

- BaseCraft writes with SQLite's rollback journal and full synchronous mode. After a crash or power loss, an unfinished transaction is rolled back the next time a session opens the file for writing: you keep the data as of the last completed save.
- If a crashed file is opened by a session that cannot write, it shows "This database was not closed properly and must be recovered before it can be viewed. Take it over to repair it." Click **Take over**.
- Upgrading a file to a newer format first makes a backup copy named `<name>.backup-YYYYMMDD-HHMMSS.basecraft` beside it, and tells you where.

## Compact and Repair

**File › Compact and Repair** (also **Database Tools › Compact and Repair Database**) rebuilds the file.

1. BaseCraft makes a backup copy.
2. It writes a compacted copy to a temporary file and runs SQLite's integrity check on it.
3. Only if the check passes does it replace the original, in one rename.

If the check fails, the original is not changed ("The database is damaged and could not be repaired. The original file was not changed."). The result message shows the size before and after, the backup path, and any problems repaired. A shared data file must be open by you alone to be compacted.

To compact automatically, tick **Compact on Close** in **File › Options › Current Database**. It never runs on a read-only base or a shared data file. The backup is deleted only if the compact succeeded and repaired nothing.

## Save As and backups

- **File › Save As › Save Database As** writes a checked copy (the same integrity check as above) under a new name, then opens the copy. The original is never changed. If the copy fails the check, it is deleted ("The copy of the database failed the integrity check: it was deleted. The original file was not changed.").
- **Back Up Database** writes a dated copy beside the base and keeps your base open. Linked tables' data is not in the copy.
- **Save for runtime** writes a `.basecraftr` copy. See [Runtime Mode](Runtime-Mode).
- Save As works on a read-only database.

## Passwords for servers

Server passwords are never written into a front-end. They are optionally stored encrypted with the operating system's protection, and never stored on Linux without a keyring. See [PostgreSQL](PostgreSQL#passwords).

## See also

[Runtime Mode](Runtime-Mode) · [Split Database](Split-Database) · [Macros and Events](Macros-and-Events) · [Options](Options) · [Troubleshooting](Troubleshooting)
