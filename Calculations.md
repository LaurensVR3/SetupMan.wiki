# How it is calculated

SetupMan shows a lot of numbers. This section explains how each one is worked out, so you can trust it, check it, or know when not to.

Two principles run through all of them:

1. **No invented physics.** SetupMan uses what the game reports and what you did before (your own setups, your own laps). Where it uses a rule of thumb, it says so.
2. **Show the working.** Most pages have a **How this is calculated** section with the actual numbers used.

| Calculation | Used on | Page |
|---|---|---|
| How alike two setups are, duplicates | Compare, Similarity map, Remove duplicates | [Similarity and duplicates](Calc-Similarity-and-duplicates) |
| Versions, families, the probable history | History tab, Families tab | [Versions and families](Calc-Versions-and-families) |
| Race and qualifying fuel, stints | Fuel calculator, Race prep | [Fuel](Calc-Fuel) |
| Time lost in a pit stop | Fuel calculator, Race prep | [Pit stop time loss](Calc-Pit-stop-time-loss) |
| Fuel to add, tyre pressures, timed race end | Pit stop page | [Pit stop advice](Calc-Pit-stop-advice) |
| Which setup you are driving | Recording, Manual setup select | [Setup recognition](Calc-Setup-recognition) |
| Which setup to use tonight | Race prep | [Race prep ranking](Calc-Race-prep-ranking) |
| Pressures and ducts for another temperature | Adjust for another temperature | [Temperature adjustment](Calc-Temperature-adjustment) |
| Full laps, sessions, lap alignment, turns, brake wear | Telemetry, Lap analysis | [Telemetry](Calc-Telemetry) |
| The fastest drivable combination of your laps | Lap analysis, track page | [Optimal lap](Optimal-lap#how-it-is-calculated) |

## Laps that count

Many calculations use "clean" or "valid" laps. In SetupMan:

| Term | Meaning |
|---|---|
| **Valid lap** | The game says the lap is valid (ACC). AC has no such flag, so every AC lap counts as valid. |
| **Clean lap** | A valid lap that is not an out-lap, an in-lap or a lap with a pit stop. Used for averages. |
| **Full lap** (telemetry) | Starts and ends at the line and is as long as the track. Laps through the pit lane are full laps. |
| **External lap** | From someone else's data pack. Never counts in your own numbers. |
