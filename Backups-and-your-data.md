# Backups and your data

## Two kinds of backup

| Kind | What it holds | Restoring |
|---|---|---|
| **Setups folder backup** | A copy of one game's setups folder (ZIP) | Makes the game's setups folder **exactly** as it was |
| **Full SetupMan backup** | Everything: all versions, history, notes, lap times, settings, telemetry notes and reference laps, SetupMan's extra telemetry logs, plus a backup of each setups folder | Restores SetupMan completely (it restarts) |

![Settings → Backups & bin](images/settings-backups.jpg)

- A setups folder backup is made **automatically** before folder management is enabled and before bulk changes.
- **Create backup now** / **Create full backup now** make one any time.
- **Restore from a file…** restores a full backup from another PC or drive.
- Before every restore, SetupMan backs up the current state, so a restore can be undone.
- A folder backup made of another folder (another PC, or before the setups folder changed) is restored into the current setups folder; the confirmation says so.

The game's own telemetry files (ACC's MoTeC folder) and the AC telemetry SetupMan records are **not** in full backups: they are large, and the MoTeC files are the game's.

## The bin

Deleted setups go to the **bin** (Settings → Backups & bin) for **30 days**, with all their versions. **Restore** puts a setup back in SetupMan, hidden from the game.

## Where everything is

Everything is in `%APPDATA%\SetupMan` on your own PC (type it in Explorer's address bar):

| File or folder | What it holds |
|---|---|
| `settings.json` | Your settings |
| `library.db` | Every setup version, notes, family trees, laps and sessions |
| `backups\` | Setups folder backups, per game |
| `full-backups\` | Full SetupMan backups |
| `telemetry\` | SetupMan's extra telemetry logs, data pack telemetry, recorded AC telemetry |
| `maps\` | Terrain and offline aerial photos for the 3D view |
| `logos\` | Brand logos, cached |
| `setupman.log` | The log ([Troubleshooting](Troubleshooting)) |

## Privacy

SetupMan has **no account, no tracking and no analytics**. It goes online only for brand logos (Wikimedia Commons, cached), your next LFM race (only with your LFM ID), 3D terrain and photos (only when you open a track in 3D or choose to download photos), and feedback buttons (only when you click one). The full list: **[docs/PRIVACY.md](https://github.com/LaurensVR3/SetupMan/blob/main/docs/PRIVACY.md)**.
