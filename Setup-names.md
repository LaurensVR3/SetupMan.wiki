# Setup names

Setup names carry a lot of information. SetupMan reads it, can tidy names into one standard, and can name new saves for you.

## What SetupMan reads from a name

| Part | Examples | Meaning |
|---|---|---|
| Initials | `ABC`, `BGK` | Who made it |
| Session | `Q`, `R`, `ENDU`, `HL` | Qualifying, race, endurance |
| Temperature | `3040`, `23C`, `23-27C` | See below |
| Game version | `1.10.4` | The ACC version it was made for |
| Lap time | a lap time in the name | What it did |
| Codes | `WET`, `LFM`, your own | Anything else that recurs |

Correct what SetupMan read on the setup's **Notes & details** tab.

The track page's **Game version** column shows the version from the name, or, in *italics*, an estimate from the date the file was last saved (ACC's release dates, so a file saved in the week after 1.10.4 came out gets 1.10.4).

## Temperatures in names

People write temperatures differently. By default:

- **two numbers** are air and track temperature as the game shows them: `3040` = air 30 °C, track 40 °C,
- **one number** (`23C`) is the air temperature,
- **a dash** (`23-27C`) is a range.

In **Settings → General → Temperatures in setup names** you set this **per author**: by the initials at the front of the name, or by a word anywhere in it (for example "CDA" in "R 2327 1.10.4 CDA M LFM"). The list shows example names with how they are read, recurring words without a known author (select one to add a rule), and, where you recorded laps with those setups, which reading fits the measured temperatures best.

Temperatures from names are used by [Race prep](Race-prep), [Setup recognition](Setup-recognition) and [Adjusting for temperature](Adjusting-for-temperature).

## The naming standard

SetupMan suggests names in one order: **initials, session, temperature, game version, codes, then the rest of the old name**. For example `ABC R 3040 1.10.4 WET`.

- On a setup: **Use this name**.
- On a track page: select setups → **Apply naming standard**.
- On the game page: **Apply naming standard…** lists every proposed new name for all cars and tracks first. Deselect any setup that should keep its name.

![Apply naming standard: every proposed name first](images/dlg-naming.jpg)

Renaming files in the game folder needs [folder management](Folder-management).

## Naming new saves automatically

With [folder management](Folder-management) enabled, **Settings → Games** can name new saves for you (auto-rename):

- your initials (Settings → General), unless the name already has initials,
- the session you saved in (in practice: the session of the setup it was made from),
- the air and track temperature at that moment, as the game shows them, rounded (air 30.7 °C and track 39.1 °C give `3139`),
- the game version.

The game still knows such a setup by its old name. When you save it again under that name, SetupMan stores the save as a **new version of the renamed setup** and updates the renamed file, so no second copy appears.
