# Supported games

| Game | Status |
|---|---|
| **Assetto Corsa Competizione (ACC)** | Everything in this wiki. Driven on a sim rig and in online races. |
| **Assetto Corsa (AC)** | Setups, history, changing values with limits, lap recording, telemetry recording, pit stop advice, 3D. Driven on a sim rig. |
| **Assetto Corsa EVO (AC EVO)** | Setups, history, changing values with limits, lap recording, pit stop advice, telemetry, 3D. Driven on a sim rig. |
| **Assetto Corsa Rally (AC Rally)** | Setups, history, changing numbers with limits, stages with telemetry, 3D on real roads. Driven on a sim rig. |
| **Le Mans Ultimate (LMU)** | New in 1.0.10. Setups, history, changing values in steps, folder management, lap recording, telemetry recording, pit stop advice, 3D. Driven on a sim rig. |

All of it was tried on **one** PC, with the cars and tracks one driver has. [Ten minutes of testing](Help-test-SetupMan) with yours helps most.

The up-to-date feature table per game is in the repository: **[docs/COMPATIBILITY.md](https://github.com/LaurensVR3/SetupMan/blob/main/docs/COMPATIBILITY.md)**, and inside SetupMan under **Settings → About**.

## What differs per game

### ACC
Setups are JSON files in `Documents\Assetto Corsa Competizione\Setups\<car>\<track>`. Values are shown in real units for every car (from the open-source Race Element project). Live data comes from ACC's shared memory; telemetry from ACC's own MoTeC files.

ACC ride heights can differ a few mm from the game: ACC adjusts them per track (Balance of Performance) and those numbers are not published.

### AC
Setups are INI files in `Documents\Assetto Corsa\setups\<car>\<track>`. Real values come from the car's data in the installed game, so on a PC without AC the values stay as stored in the file. AC stores some settings below zero (camber, for example); these can be changed below zero too.

What AC reports while you drive is less than ACC:
- No valid-lap flag: every lap counts as valid.
- No pit menu, mandatory stops, maximum stint time or rain tyres. The Pit stop page then shows the pressure change per tyre instead of the value to set.
- No setup name. SetupMan uses the file the game opened last (needs a Windows setting, see [Setup recognition](Setup-recognition)) and the start fuel.
- A setup of another track, or of AC's `generic` folder (Any track): the file the game opened decides, or you choose it. Laps are kept per track.
- **Limits** come from the car's data in the installed game, mods included. Values outside are refused; only fuel is just marked.
- `last.ini` is AC's copy of the last setup you loaded; SetupMan ignores it.

AC writes no telemetry files of its own, so SetupMan records it: see [AC and AC Rally telemetry recording](AC-telemetry-recording).

### AC EVO
Setups are `.carsetup` files. The file does not name its settings: the settings SetupMan is sure of can be changed, the others are only shown. Values are stored in real units.

- **Limits** of 71 cars are known, with the game's steps. Values outside are refused. They belong to one build of the game: after an update they are only marked in orange, until they are checked again.
- **Laps** are recorded, with pit stop advice. AC EVO does not show which setup you opened, so SetupMan goes by the **values** (fuel, TC, ABS); setups with equal values can't be told apart.
- **Telemetry** comes from AC EVO's own MoTeC files (`Saved Games\ACE\MoTec`), for as many laps as the setup's Telemetry laps value.

### AC Rally
AC Rally keeps all setups in one save file. SetupMan changes numbers in it only when you select **Write to AC Rally**, with the game closed and after a backup. New setups are made in the game. Limits of 20 cars are known; a value outside is marked in orange. **Stages** are recorded like laps, with telemetry and 3D: see [Rally stages](Rally-stages). There are no pit stops, so no fuel plans or pit stop advice.

### LMU
Setups are `.svm` files in the game's own folder, `UserData\player\Settings\<track>`, one folder per track for every car. Each setting is stored as a step number; SetupMan changes the step and shows the value the game will show where your other setups tell it. LMU needs **Settings → Gameplay → Enable Plugins** for laps and telemetry, and gives no lap time for out-laps, pit laps and laps with a cut: SetupMan times and marks those itself. Everything about LMU: [Le Mans Ultimate](Le-Mans-Ultimate).

## Help a game move forward

The fastest way forward is a short test report from players: see [Help test SetupMan](Help-test-SetupMan).
