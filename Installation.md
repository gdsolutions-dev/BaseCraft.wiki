BaseCraft is free and open source. Download the installer for your system from the Releases page, run it, and you are ready to work.

## Download

All builds are on the [Releases page](https://github.com/gdsolutions-dev/BaseCraft/releases). They are early previews: keep backups of important data.

| System | File to download |
|---|---|
| Windows | `BaseCraft-x.y.z-win-x64.exe` (installer) or the `.zip` (portable) |
| macOS (Apple silicon) | `BaseCraft-x.y.z-mac-arm64.dmg` or `.zip` |
| Linux (x64) | `BaseCraft-x.y.z-linux-amd64.deb`, `BaseCraft-x.y.z-linux-x86_64.AppImage` or `.tar.gz` |
| Linux (ARM64) | `-linux-arm64.deb`, `-linux-arm64.AppImage` or `-linux-arm64.tar.gz` |

You do not need a server, Python or any other runtime for solo use. There is no account and no telemetry.

## Windows

1. Download the `.exe` installer and run it.
2. Follow the installer.
3. Start BaseCraft from the Start menu.

The portable `.zip` needs no installation: unzip it and run the program.

The builds are signed by SARL IN SET. Because the certificate is new, Windows SmartScreen may still show a warning for a while.

> **Note:** If SmartScreen warns you, choose **More info**, then **Run anyway**.

## macOS

1. Download the `.dmg` (Apple silicon).
2. Open it and drag BaseCraft to your Applications folder.
3. Start BaseCraft.

The app is signed and notarized by Apple, so macOS opens it without a warning. There is no Intel build.

## Linux

**Debian and Ubuntu (`.deb`):**

```sh
sudo apt install ./BaseCraft-x.y.z-linux-amd64.deb
```

**AppImage:** make the file executable, then run it.

```sh
chmod +x BaseCraft-x.y.z-linux-x86_64.AppImage
./BaseCraft-x.y.z-linux-x86_64.AppImage
```

**tar.gz:** unpack it and run the program inside.

> **Note:** The ARM64 builds have not been tested on an ARM machine yet. Please report any problem in the project's issues.

Here is BaseCraft on Debian, with a database imported from Access:

![Table Design on Debian](https://raw.githubusercontent.com/gdsolutions-dev/BaseCraft/main/docs/images/linux/table-design.png)

## First start

Start BaseCraft. The **File** screen opens with the list of recent databases. To make your first database, see [Getting Started](Getting-Started).

Database files use the extension `.basecraft`. BaseCraft registers it, so a double-click on such a file opens it. Files with the extension `.basecraftr` open in [Runtime mode](Runtime-Mode).

## Update

Install the new version over the old one. After an update, open each of your databases once in BaseCraft: it upgrades the file format if needed and writes a backup copy first.

> **Note:** A database upgraded by a newer version may not open in an older one. Keep a backup before upgrading.

## Build from source

You need [Node.js](https://nodejs.org/) 24 or later (BaseCraft uses the built-in `node:sqlite`).

```sh
npm install
npm run dev        # start the app in development mode
npm test           # unit tests
npm run dist:win   # Windows installer and zip, in dist/ (run on Windows)
npm run dist:linux # Linux .deb, AppImage and tar.gz, in dist/ (run on Linux)
npm run dist:mac   # macOS dmg and zip, in dist/ (run on macOS)
```

The stack is Electron, React, TypeScript, Vite, Glide Data Grid and SQLite.

See also: [Getting Started](Getting-Started), [Runtime Mode](Runtime-Mode), [Troubleshooting](Troubleshooting).
