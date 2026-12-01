# Installing SetupMan

SetupMan is one program file, `SetupMan.exe`. There is no installer. It runs from any folder and keeps its own data in `%APPDATA%\SetupMan`. You need Windows 10 or 11 (64-bit) and a web browser.

The full guide, with upgrading, checking the download and uninstalling, is in the repository: **[docs/INSTALL.md](https://github.com/LaurensVR3/SetupMan/blob/main/docs/INSTALL.md)**. The short version:

1. Download `SetupMan.exe` from the [latest release](https://github.com/LaurensVR3/SetupMan/releases/latest).
2. Put it in a folder of its own, for example `C:\Tools\SetupMan`.
3. Double-click it. Windows may say it doesn't know the program yet: choose **More info → Run anyway**. SetupMan is not signed with a paid certificate; the install guide explains how to check the file.
4. Your browser opens SetupMan at `http://setupman.localhost`. Installed games are found automatically.

## The tray icon

SetupMan runs in the background with an icon next to the clock (click the `^` arrow if it is hidden).

- **Left-click**: open SetupMan in the browser.
- **Right-click**: **Open SetupMan**, **Start with Windows**, **Stop SetupMan**.

Closing the browser does not stop SetupMan. That is on purpose: it keeps recording laps and watching your setups folder.

## Upgrading

Everything you have (setups, history, notes, laps, settings) lives in `%APPDATA%\SetupMan`, not in the program file. To upgrade:

1. Right-click the tray icon → **Stop SetupMan**.
2. Replace `SetupMan.exe` with the new one, in the same folder.
3. Start it. **Settings → About** shows the version.

Want a safety net first? **Back up now** in **Settings → Backups & bin** (see [Backups and your data](Backups-and-your-data)). Coming from 0.25 or older: everything is kept.

## Next

- [First start and the overview](First-start-and-the-overview)
- [Supported games](Supported-games)
