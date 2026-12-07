# Backups and your data

## Two kinds of backup

| Kind | What it holds | Restoring |
|---|---|---|
| **Setups folder backup** | A copy of one game's setups folder (ZIP) | Makes the game's setups folder **exactly** as it was |
| **SetupMan backup** | Everything, for all games: all versions, history, notes, lap times, settings, telemetry notes and reference laps, extra logs and kept laps | Restores SetupMan completely (it restarts) |

![Settings → Backups & bin](images/settings-backups.jpg)

- A setups folder backup is made **automatically** before folder management is enabled and before bulk changes.
- **Back up setups folder** (per game) makes a setups folder backup; **Back up now** a SetupMan backup. **Download complete ZIP** puts everything, with a copy of every setups folder, in one file for another drive or PC.
- **Restore from a file…** restores one from another PC or drive.
- Before every restore, SetupMan backs up the current state, so a restore can be undone.
- A folder backup made of another folder (another PC, or before the setups folder changed) is restored into the current setups folder; the confirmation says so.

## The backup folder

Choose a folder of your own (Settings → Backups & bin): OneDrive, a NAS, a USB drive. SetupMan backs up there **by itself after changes**, at most every 6 hours and never while driving. The 10 newest backups stay, and the last of every month for a year. Without it, or when it can't be reached, backups stay on this PC and are moved into the folder later.

In the folder each backup is a small ZIP; extra logs and kept laps are copied next to it once. The network PIN and MapTiler key are never copied, and a restore keeps this PC's own.

## Telemetry files

Files the games write (MoTeC) and the ones SetupMan records are not in a SetupMan backup, because they are large. Per game, Settings → Backups & bin → **Telemetry files** copies each file to the backup folder once, never while driving.

- A copy stays when you delete the session in SetupMan.
- **Restore telemetry…** puts back the files that are missing, and never replaces one. A file that was cut short stays as the game left it; the copy in the backup folder stays whole.

## The bin

Deleted setups go to the **bin** (Settings → Backups & bin) for **30 days**, with all their versions. **Restore** puts a setup back in SetupMan, hidden from the game.

## Where everything is

Everything is in `%APPDATA%\SetupMan` on your own PC (type it in Explorer's address bar):

| File or folder | What it holds |
|---|---|
| `settings.json` | Your settings |
| `library.db` | Every setup version, notes, family trees, laps and sessions |
| `backups\` | Setups folder backups, per game |
| `full-backups\` | SetupMan backups, without a backup folder |
| `telemetry\` | Extra telemetry logs, recorded AC, AC Rally and LMU sessions, kept laps and data pack telemetry |
| `backup-folder.json` | Which backup folder you chose |
| `maps\` | Terrain and offline aerial photos for the 3D view |
| `logos\` | Car and game logos, cached |
| `setupman.log` | The log ([Troubleshooting](Troubleshooting)) |

## Privacy

SetupMan has **no account, no tracking and no analytics**. It goes online only for logos (Wikimedia Commons, and iRacing's own logo page for the iRacing logo; cached), your next LFM race (only with your LFM ID), 3D maps, roads, terrain and photos (only when you open a track in 3D or choose to download photos), and feedback buttons (only when you click one). The full list: **[docs/PRIVACY.md](https://github.com/LaurensVR3/SetupMan/blob/main/docs/PRIVACY.md)**.
