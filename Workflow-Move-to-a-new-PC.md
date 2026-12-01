# Workflow: move to a new PC

Everything SetupMan knows lives in `%APPDATA%\SetupMan`. A **full backup** carries it to another PC.

## On the old PC

1. **Settings → Backups & bin → Download complete ZIP**, to a USB stick or cloud folder. With a **backup folder** that both PCs can reach, the backup is there already.
2. For the telemetry files themselves: enable **Telemetry files** for the game in the same tab and let them be copied, or copy the game's folder yourself.

The ZIP holds every setup version, history, notes, lap times, settings, telemetry notes and reference laps, extra logs, kept laps and a backup of each setups folder.

![Settings → Backups & bin](images/settings-backups.jpg)

## On the new PC

1. Install SetupMan ([Installing SetupMan](Installing-SetupMan)).
2. **Settings → Backups & bin → Restore from a file…** and choose the backup. SetupMan restarts with everything restored.
3. Check **Settings → Games**: if the setups folder is in a different place, choose it.
4. Folder management is tied to one folder: enable it again for the new folder (with a new backup).

Before every restore, SetupMan backs up the current state, so a restore can be undone.

## Only the setups folder

A **setups folder backup** of a game can also be restored into the current setups folder on another PC; the confirmation says so.
