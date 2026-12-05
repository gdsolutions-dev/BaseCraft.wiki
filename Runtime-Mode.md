Give your users a database they can run but not design, using a `.basecraftr` file.

Like Access's `.accdr`, a base saved with the extension **`.basecraftr`** opens in **runtime mode** in BaseCraft: no Design view, no design tools, no Access import, run mode always on, and no Shift bypass of the startup options. It is the same file format as `.basecraft` (an ordinary SQLite database), so BaseCraft is the only thing your users install. BaseCraft is free.

## Create a `.basecraftr` file

1. **Prepare the base** in BaseCraft, under **File › Options › Current Database**:
   - Set **Application Title**.
   - Choose the form shown at opening in **Display Form**.
   - Clear **Display Navigation Pane** if users should stay in your forms.
   - A macro named `AutoExec` runs at each opening, after the startup form.
2. **Preview it.** Tick **Open in run mode**, then close and reopen the base. Hold Shift while opening to bypass the startup options.
3. **Save it for runtime.** Choose **File › Save for runtime (.basecraftr)**. BaseCraft writes a checked copy and leaves your own base open. Keep your `.basecraft` file: it is the one you design in.
4. **Give the `.basecraftr` file to your users.** They install BaseCraft from the [Releases page](https://github.com/gdsolutions-dev/BaseCraft/releases). A double-click opens the file in runtime mode. BaseCraft registers `.basecraftr`; on Linux it declares `application/x-basecraft-runtime`.

> **Note:** Runtime mode prevents design changes; it does not protect the data. A `.basecraftr` file is still an ordinary SQLite database and, unless the base hides it, the Navigation Pane lists every object.

## Macros and action queries

Each user clicks **Enable Content** once, or an administrator trusts the folder. See [Security and Trusted Folders](Security-and-Trusted-Folders).

## Several users

1. Split the base with [Split Database](Split-Database), or [move the data to a server](Move-to-Server).
2. Put the data file on a share (or the data on the server).
3. Save the front-end for runtime and put it on the share.

BaseCraft opens a `.basecraftr` front-end on a share from a **local copy** in the user's data folder, and copies it again when the original changes. To publish a new version, replace the front-end on the share: each workstation takes it at its next opening.

## After updating BaseCraft

Open your `.basecraft` once to upgrade it, then save it for runtime again. A `.basecraftr` base never upgrades the file format: it is refused when it needs an upgrade, with the message "This runtime database was saved by an earlier version of BaseCraft. Open the original .basecraft file with BaseCraft to upgrade it, then use File › Save for runtime again."

## The separate BaseCraft Runtime is being replaced

The separate **BaseCraft Runtime** product (`BaseCraft-Runtime-x.y.z-<os>-<arch>`) is **replaced by BaseCraft and `.basecraftr`**. It is still published in the current release so you can move your users over, and it will no longer be published after that. It also opens `.basecraftr` files (on Windows it is listed under *Open with*, never as the default; on Linux and macOS it is a secondary application for them).

To move your users over, install BaseCraft on their workstations and give them `.basecraftr` files.

## See also

[Security and Trusted Folders](Security-and-Trusted-Folders) · [Split Database](Split-Database) · [Options](Options) · [Macros and Events](Macros-and-Events) · [Installation](Installation)
