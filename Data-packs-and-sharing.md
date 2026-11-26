# Data packs and sharing

A **data pack** sends setups together with your laps and telemetry to other SetupMan users, as one ZIP file.

## Making a data pack

Use **Add to data pack** on:
- a setup (under **More**),
- the setup list of a track page,
- a session on the Telemetry page (the whole session with its setup),
- a lap in Lap analysis.

The **Data pack** button at the bottom right reopens the selection.

![Create data pack: per setup, choose what goes in](images/dlg-datapack.jpg)

Per setup you choose:
- **Telemetry**: fastest lap, fastest lap per session, all valid laps, or selected sessions,
- **Include lap time summary**,
- **Include version history** and **Include notes** (off by default).

Only the chosen laps are cut out of the telemetry files, about 1 to 2 MB per lap. The cut files also open in MoTeC i2. The pack names you by your **initials only** (Settings → General).

**Export my fastest laps as data pack** (Settings → Data packs) exports your fastest lap of every car on every track, with the extra log where recorded, as reference laps for others.

## Importing a data pack

Use **Import data pack** on the start page or in Settings → Data packs, or drop the file on any page. SetupMan shows what is inside first.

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

- **Download** gives the game's own setup files in a ZIP, without SetupMan's notes, for the game or other tools. For AC Rally it gives the settings as text.
- **Drop files** anywhere on a track page to add setups: the game's setup files, ZIP files or older shared setups (`.setupman` files).

## Related

- [Workflow: share setups and laps](Workflow-Share-setups-and-laps)
