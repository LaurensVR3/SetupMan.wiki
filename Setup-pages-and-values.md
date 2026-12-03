# Setup pages and values

Open a setup from a track page. A setup page has four tabs: **Setup**, **History**, **Lap times** and **Notes & details**, plus **Fuel calculator** and **More** at the top right.

![A setup page: the values laid out like the game's setup screens](images/setup-values.jpg)

## The Setup tab

Values are laid out like the game's own setup screens. For ACC that is the tabs Tyres, Electronics, Fuel & strategy, Mechanical grip, Dampers and Aero, with the game's own names, and per-wheel settings side by side (left front, right front, left rear, right rear).

Values are shown as the game shows them:

| Setting | Shown as |
|---|---|
| Camber, toe, caster | degrees (caster from the car's own table) |
| Ride height | mm |
| Wheel rate | N/m |
| Brake bias | % |
| Tyre pressure | psi |
| Dampers and other step settings | clicks, as the game shows them |

For ACC, SetupMan knows these numbers for every car. For AC, it reads them from the car's data in the installed game. AC EVO and AC Rally store real values already. LMU stores a step number with the text the game showed: SetupMan shows that text, and after a change the value worked out from your other setups of the car ([Le Mans Ultimate](Le-Mans-Ultimate#setups)). Where SetupMan doesn't know a car, you see the game's own steps (clicks).

- **Grey values** are ignored when comparing setups (car name, tyre set, telemetry laps, ACC's fuel-per-lap estimate). See [Comparing setups](Comparing-setups).
- **Also show hidden settings** shows values the game keeps in the file but doesn't show on its setup screens.

## Changing values

Click **Change values**, use − and +, then:

- **Save as new version**: the setup changes, the old version is kept in its history.
- **Save as new setup**: a copy with a new name.

![Changing values with − and +](images/setup-edit.jpg)

With [folder management](Folder-management) enabled, the game receives the change straight away. AC Rally's save file only gets it with **Write to AC Rally**, with the game closed.

## Limits

Point at a number to see the lowest and highest value the car allows. − and + follow the game's own steps.

![A tyre pressure outside the limits of the car, marked in orange](images/setup-limits.jpg)

| Game | Known for | Outside the limits |
|---|---|---|
| **AC EVO** | 71 cars, complete (one build of the game) | Refused. After a game update: marked in orange, until the limits are checked again |
| **AC** | Every car of the installed game, mods included | Refused; fuel is only marked |
| **ACC** | Nearly everything of 6 cars; pressures, caster and wheel rates of most others | Marked in orange, never refused |
| **AC Rally** | 20 cars | Marked in orange, never refused |
| **LMU** | Not known yet | − and + change the game's steps |

**Orange** means outside. A value that is already in your setup and outside stays; only a change you make yourself is checked. A setting without a limit has none that is known. A limit that is wrong? Please tell us: [values form](https://github.com/LaurensVR3/SetupMan/issues/new?template=2-values.yml).

## The More menu

![The More menu of a setup](images/setup-more-menu.jpg)

| Item | What it does |
|---|---|
| **Rename** | Give the setup a new name (in the game folder too, with folder management) |
| **Adjust for another temperature** | [Adjusting for temperature](Adjusting-for-temperature) |
| **Download … setup file** | The game's own file, without SetupMan's notes |
| **Delete…** | Moves the setup to the bin (kept 30 days) |

## Notes & details

Your own notes, and the details SetupMan read from the name: initials, session (Q, R, Endurance), temperature, game version, lap time and your codes. Correct them here when the name reads wrong. See [Setup names](Setup-names).

![Notes and details](images/setup-notes.jpg)

## Related

- [Versions and families](Versions-and-families): the History tab
- [Lap times and sessions](Lap-times-and-sessions): the Lap times tab
