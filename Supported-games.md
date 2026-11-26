# Supported games

| Game | Status |
|---|---|
| **Assetto Corsa Competizione (ACC)** | Everything in this wiki. Tested on a sim rig and in online races. |
| **Assetto Corsa (AC)** | Setups, history, changing values, lap recording and pit stop advice. Telemetry recording comes in the next release. **Needs players to test.** |
| **Assetto Corsa EVO (AC EVO)** | Setups and history, folder management. **Needs players to test.** |
| **Assetto Corsa Rally (AC Rally)** | Setups and history, read only. **Needs players to test.** |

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
- Setups in AC's `generic` folder (Any track) are not recognised automatically.
- `last.ini` is AC's copy of the last setup you loaded; SetupMan ignores it.

AC writes no telemetry files of its own, so SetupMan will record AC's telemetry itself: see [AC telemetry recording](AC-telemetry-recording).

### AC EVO
Setups are `.carsetup` files. The file does not name its settings, so some setting names are SetupMan's best reading and may change. Values are already stored in real units. Changing values and live data wait until the game's format and interface are confirmed.

### AC Rally
AC Rally keeps all setups in one save file. SetupMan never writes that file: change, rename or remove setups in the game. Download gives the settings as text. As a rally game it has no pit stops, so no fuel plans or pit stop advice.

## Help a game move forward

The fastest way to get AC, AC EVO and AC Rally to the same level as ACC is a short test report from players: see [Help test SetupMan](Help-test-SetupMan).
