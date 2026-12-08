# Troubleshooting

## The log file

SetupMan writes what it does to `%APPDATA%\SetupMan\setupman.log`: when a game starts and stops, when you start and stop driving, every recorded lap with what the game reported, which setup it recognised and why, and what changed in the setups folder. Type the path in Windows' Run box (Windows key + R) to open it. Opened from another device over the network, the log downloads.

When something doesn't work as expected, this file shows what SetupMan saw. Your Windows user name, computer name, addresses on your network and network folders are left out; your setup names and the folders of your games are in it. Attach it to a [problem report](https://github.com/LaurensVR3/SetupMan/issues/new/choose) if you like; it only leaves your PC when you do.

## Common questions

**My game isn't on the start page.**
Settings → Games: set it to **Always** and choose its setups folder.

**"No setups found".**
Choose the folder that contains the car folders: `Documents\Assetto Corsa Competizione\Setups` for ACC, `Documents\Assetto Corsa\setups` for AC, `Saved Games\ACE\Car Setups` for AC EVO, `<Steam library>\steamapps\common\Le Mans Ultimate\UserData\player\Settings` for LMU, and the folder with `CarSetupsDataSaveSlot.sav` for AC Rally (`%LOCALAPPDATA%\acr\Saved\SaveGames`).

**The wrong setup was recognised.**
Use **Change setup…** under the top bar while driving, or on the setup's Lap times tab afterwards. In ACC, leave the pit strategy as the setup has it until you are out of the pits. See [Setup recognition](Setup-recognition).

**LMU: no laps are recorded, or a notice says LMU shares no live data.**
In LMU, switch on **Settings → Gameplay → Enable Plugins** and restart LMU. See [Le Mans Ultimate](Le-Mans-Ultimate).

**AC never recognises the setup.**
Check Settings → Games → Setup recognition: Windows must record when files are opened. See [Setup recognition: AC](Setup-recognition#ac).

**A value is orange.**
It is outside the limits SetupMan knows for the car. Point at it. Is the limit wrong? Send a [values report](https://github.com/LaurensVR3/SetupMan/issues/new?template=2-values.yml).

**My stage or track can't be found in 3D.**
Select **Location…** on the 3D view and enter coordinates or a village nearby. Fictional places can't be found. "OpenStreetMap is busy": try again later; nothing is lost.

**The game shows a changed setup, but I loaded another track.**
Setups belong to a track: load the track they are for.

**Manual setup select keeps appearing.**
Two of your setups have the same fuel, pit-strategy pressures and electronics (in AC EVO: the same fuel, TC and ABS). One click sets it. Giving one of them a different pit-strategy pressure (or fuel) tells them apart for good.

**A setup value differs from the game.**
ACC ride heights can differ a few mm (ACC adjusts them per track). For other values and limits, please send a [values report](https://github.com/LaurensVR3/SetupMan/issues/new?template=2-values.yml) with a screenshot of the game's setup screen.

**A telemetry lap says "No data".**
ACC kept only that lap's time. Give your setups Telemetry laps 99 (Settings → Telemetry → Games) so ACC keeps every lap.

**My session doesn't appear on the Telemetry page.**
SetupMan reads telemetry only after you stop driving, and ACC writes its file when you leave the session. Use **Check for new files** on the Telemetry page.

**The Pit stop page says "(if you lead)".**
SetupMan can't reach ACC's broadcasting connection, or you play AC. See [Pit stop advice](Pit-stop-advice#end-of-a-timed-race).

**My phone can't open SetupMan.**
See [Other devices and network](Other-devices-and-network#if-it-does-not-work).

**Something is still wrong.**
Ask in [Discussions](https://github.com/LaurensVR3/SetupMan/discussions) or [report a problem](https://github.com/LaurensVR3/SetupMan/issues/new/choose).
