# iRacing, RaceRoom and AMS2

New in SetupMan 1.0.13, and **not yet driven with**. These three games were added from their official documentation and open-source sim racing tools (the iRacing SDK, Sector3's r3e-api, Reiza's shared memory header, CrewChief), without the games at hand. They were checked with setups players shared, iRacing's exported setup pages, RaceRoom's own car list and a simulation of each game's live data. If you drive one of them, a short [test report](Help-test-SetupMan#iracing-raceroom-and-ams2-new-in-1013) helps a lot, also when everything works.

## What all three have in common

- **Encrypted setup files.** SetupMan keeps every file and every version of it, backs the folder up, exports the real files and records which setup you drove with which lap times. It doesn't break the encryption, so it can't change values.
- **Comparing**: a setup whose values SetupMan doesn't know is compared by its file only. The similarity map shows a question mark, and only identical files count as duplicates.
- **Laps and telemetry** are recorded from the game's live data while you drive, 50 times per second, into MoTeC files, as for AC and LMU: see [AC, AC Rally and LMU recording](AC-telemetry-recording). [Lap analysis](Lap-analysis) and the [3D view](3D-track-view) work as for the other games.
- **Pit stop advice**: fuel from your laps. No tyre pressure target is known for these games, so pressure advice waits until you set your own in **Settings → Games**.
- **Program names**: SetupMan knows a game runs from its program name. These were taken from CrewChief and are not yet confirmed: `iRacingSim64DX11.exe`, `RRRE64.exe` (or `RRRE.exe`), `AMS2AVX.exe` (or `AMS2.exe`). If yours differs, please tell us (Task Manager → Details while the game runs).
- **Game updates**: if an update changes how a game shares its live data, SetupMan notices it, records nothing rather than wrong numbers and shows a notice.

## iRacing

### Setups
iRacing keeps setups as `.sto` files in `Documents\iRacing\setups`, one folder per car. Many drivers sort them in folders of their own inside the car folder; SetupMan reads those too (up to four folders deep).

The **track** comes from the nearest folder or the file name, when it names a track: "Spa", "Watkins Glen", "RBR", "Monza 2024" and so on. Setups that name no track are for **Any track**: they are offered at every track, in Race prep and when SetupMan recognises the setup you drive.

### Values
iRacing encrypts the setup itself, but shows its values in two ways, and SetupMan uses both:

1. **Export** in iRacing's garage: after saving a setup, click Export. iRacing writes a page next to the setup (same name, `.htm`), and SetupMan reads it within seconds.
2. **Driving with the setup unchanged**: iRacing reports the values of the loaded setup in its live data and in its own telemetry files (`.ibt`). SetupMan reads them during the session and from the telemetry files after iRacing closes.

Values are kept per exact file, so a setup changed later gets new values only when iRacing shows them again. They are shown in iRacing's own words and units, grouped like the garage, with the four corners side by side. Temperatures, tread, corner weights and the aero calculator are shown but not compared. The notes of a setup are shown too.

### Laps and setup recognition
- iRacing says which setup is loaded, so SetupMan records your laps with that setup.
- iRacing has no "lap valid" flag: a lap during which your incident count rises or the car leaves the track is invalid.
- iRacing reports no live tyre pressures, so the Pit stop page has no pressure advice. It does show the pit menu's fuel and pressures.
- iRacing's live data has no car position, so the track map is worked out from speed and turning, as for AC.

Car and track names, the car's class and the track's location come from iRacing's session data, after your first session.

## RaceRoom

### Setups
RaceRoom keeps setups as `.svm` files in `Documents\My Games\SimBin\RaceRoom Racing Experience\UserData\CarSetups\<track>\<layout>`. Every car of a track and layout is in one folder, and RaceRoom names each file after the car: `audi_r8_lms_gt3_evo_race.svm`. SetupMan reads the car from the name, with RaceRoom's own car list from the installed game; until it finds that list, setups are under **Car not known yet**.

- **Folder management** works as for LMU: only the setups of the car you choose are hidden or shown.
- **Renaming** and the [naming standard](Setup-names) keep the car at the start of the name, written the way RaceRoom writes names, so RaceRoom still lists the setup for that car.

### Laps and setup recognition
RaceRoom shares its live data by itself. The setup you drive is **the file RaceRoom opened last**, which needs Windows to record when files are opened: see [Setup recognition](Setup-recognition). RaceRoom reports no air or track temperature. Brake bias is shown as the front share.

## AMS2

### Before you drive: shared memory
In AMS2, set **Options → System → Shared Memory** to **Project CARS 2**. Without it SetupMan records no laps or telemetry, and a notice at the top of every page says so.

### Setups
AMS2 keeps setups as `.vts` files in one folder: `Documents\Automobilista 2\savegame\<number>\automobilista 2\vehiclesetups_1_6`. AMS2 **names the files itself**, with names like `tso55nqbbliy22oabbga.vts` that say neither car nor track.

SetupMan learns them: a setup AMS2 saves or opens while you are in a session is filed under that session's car and track. Setups of one car and track seem to share the start and end of their names; SetupMan files those along with it, until it sees a name that contradicts this. Until a setup is learned, it is under **Car not known yet**.

**SetupMan never writes into AMS2's setups folder**: no renaming, no hiding, no restoring backups there, also not with folder management, because AMS2 would no longer find its files. Every version stays in SetupMan and can be exported.

### Laps and setup recognition
The setup you drive is **the file AMS2 saved or opened last**. Brake bias and the time left in a timed session are read as other tools read them; whether they match the game is one of the first things to check.

## Related

- [Supported games](Supported-games)
- [Help test SetupMan](Help-test-SetupMan)
- [Troubleshooting](Troubleshooting)
