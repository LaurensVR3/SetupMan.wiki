# Data packs and sharing

A **data pack** sends setups together with your laps and telemetry to other SetupMan users, as one ZIP file.

## Making a data pack

**Settings → Data packs → Create data pack**. Choose:

- **setups and laps**, or a **rule** that is looked up at every export: your fastest lap of every car on every track, or all your setups for a car,
- **single laps** from one table of all your laps with telemetry, newest first: filter by car, track, date, valid laps or laps with video, sort by any column, and use **Select all shown** or **Fastest lap per session**,
- per setup the **telemetry**: fastest lap, fastest lap per session, all valid laps, or selected sessions,
- **Include lap time summary**, **Include version history** and **Include notes** (off by default), and **Include videos** to send the laps' [videos](Video-telemetry) along.

![Create data pack: per setup, choose what goes in](images/dlg-datapack.jpg)

Only the chosen laps are cut out of the telemetry files, about 1 to 2 MB per lap. The cut files also open in MoTeC i2. The pack names you by your **initials only** (Settings → General).

SetupMan **keeps what you chose**. **Edit** opens it again, and before the next export it lists what is new, updated or no longer included.

## Importing a data pack

Use **Import data pack** in Settings → Data packs, or drop the file on the start page or a track page. SetupMan shows what is inside first.

- Everything gets the **External** badge with the sender's initials.
- You can compare their laps with yours and make one your reference lap.
- External laps **never count as your own**: not in best laps, averages, Race prep, fuel per lap or temperature advice.
- A newer pack from the same person adds new versions to their setups instead of copies.
- With folder management on, you can put the new setups in the game folder straight away (a folder backup is made first).
- Setups and laps from someone else's pack can't be exported again.

![Settings → Data packs](images/settings-packs.jpg)

Settings → **Data packs** lists every pack you opened, with **Remove**. Removing a pack removes its setups, laps and telemetry; setups from it that you put in the game folder stay, as do laps you drove yourself with its setups.

## Ready-made packs

The repository's [Shareables](https://github.com/LaurensVR3/SetupMan/tree/main/Shareables) folder has data packs for ACC, such as the fastest laps of 22 tracks, to use as reference laps.

## Other ways to share

- AC Rally setups can't be put in a data pack. LMU setups, laps and telemetry can.
- **Download** gives the game's own setup files in a ZIP, without SetupMan's notes, for the game or other tools. For AC Rally it gives the settings as text.
- **Drop files** anywhere on a track page to add setups: the game's setup files, ZIP files or older shared setups (`.setupman` files).

## Related

- [Workflow: share setups and laps](Workflow-Share-setups-and-laps)
