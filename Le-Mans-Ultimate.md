# Le Mans Ultimate

New in SetupMan 1.0.10, and still in testing. Setups, changing values, laps, telemetry and 3D work on the developer's sim rig. Other cars, tracks and PCs have not been tried yet: [Help test SetupMan](Help-test-SetupMan#le-mans-ultimate-new-in-1010).

## Before you drive: switch on plugins

LMU only shares its live data when **Settings → Gameplay → Enable Plugins** is on. Switch it on and **restart LMU**: the setting only works after a restart. Without it SetupMan still reads your setups, but records no laps or telemetry. When LMU runs for half a minute without live data, a notice at the top of every SetupMan page says so.

LMU's own **auto record telemetry** setting is not needed. LMU saves its telemetry in a format SetupMan can't read, so SetupMan records LMU itself, like AC.

## Setups

LMU keeps setups as `.svm` files in its own folder: `<Steam library>\steamapps\common\Le Mans Ultimate\UserData\player\Settings\<track>`. SetupMan finds this folder through Steam. If it doesn't, choose it in **Settings → Games**.

There is one folder per track, holding the setups of **every car** of that track. Each file names its car inside, so SetupMan still shows your setups per car and track, like the other games.

- **Values** are shown as the game shows them ("-1.9 °", "136 kPa").
- **Changing values**: an LMU setup stores a **step number** for each setting, plus the text the game showed. SetupMan changes the step. Next to it you see the value LMU will show, where SetupMan can work it out from your other setups of that car: most settings change by the same amount per step, so two setups with different values are enough. Where it can't, the step is shown with "game value not known"; LMU shows the right value once you load the setup.
- **Limits** of LMU cars are not known yet.
- **Folder management** works as for the other games: only the setups of the car you choose are hidden or shown, the other cars in the same track folder stay as they are. See [Folder management](Folder-management).
- **Import**: a setup of another car is refused, because LMU would load it for the wrong car.

## Laps

Laps are recorded while you drive, with fuel, temperatures and hot tyre pressures, as for the other games ([Lap times and sessions](Lap-times-and-sessions)).

LMU itself gives **no lap time** for an out-lap, a lap that ends in the pit lane or a lap with a track-limits cut. SetupMan times those laps itself, from the game's own lap start times, and marks them as pit laps or invalid, so they never count as a best lap. The out-lap from the garage is timed from the moment you leave the garage. A lap that ends with a return to the garage (Esc) was cut short and is not kept.

A session lasts as long as LMU's session: driving out of the garage again adds to the same session, as a new **stint**. It ends when you go back to LMU's main menu or close the game.

## Which setup you drive

SetupMan takes **the setup file LMU opened last**, like in AC. That needs Windows to record when files are opened: **Settings → Games → Setup recognition** shows whether it does. See [Setup recognition](Setup-recognition#lmu). Wrong one? **Change setup…** under the top bar.

## Pit stop advice and tyre pressures

The Pit stop page works out the **fuel** from your laps. For **tyre pressures** no target is known for LMU (players' advice ranges from "as low as possible" to 27–28 psi hot), so SetupMan gives no pressure advice until you set your own target in **Settings → Games → LMU**. LMU's tyres leave the garage warm, so the advice is a change per tyre, not a cold pressure to set.

## Telemetry

SetupMan records LMU 50 times per second into MoTeC files in `%APPDATA%\SetupMan\telemetry\recorded\lmu`, with the same channel names as ACC: speed, pedals, steering, gear, rpm, TC and ABS, G-forces, suspension travel, brake temperatures, tyre pressures and temperatures. The [extra log](Brakes-and-the-extra-log) adds car position, fuel, brake bias, ride heights, downforce, tyre wear and more. Everything on the Telemetry pages works as for ACC: [Lap analysis](Lap-analysis), turns, the [3D view](3D-track-view) and [data packs](Data-packs-and-sharing). See also [AC, AC Rally and LMU recording](AC-telemetry-recording).

## Good to know

- Checked with **LMU v1.5** (game version 15000) on the day it came out: its live data is the same for SetupMan.
- **SimHub** and other tools keep LMU's live data open after the game closes. SetupMan only reads it while `Le Mans Ultimate.exe` runs, and only uses it when it comes from the LMU that runs now, so a session ends when you close LMU and the plugins notice also works with SimHub running.
- The log (`setupman.log`) has a line for every recorded lap, with what LMU reported. Attach it to a report when something looks wrong.

## Related

- [Supported games](Supported-games)
- [Help test SetupMan](Help-test-SetupMan)
- [Troubleshooting](Troubleshooting)
