# Telemetry overview

SetupMan links telemetry to the sessions and setups you drove, so you can find a lap by track, car, setup or session, and compare laps turn by turn.

## Where the telemetry comes from

**ACC** writes MoTeC telemetry files itself, in `Documents\Assetto Corsa Competizione\MoTeC`. SetupMan reads them and **never changes them**; it only moves them, to the Recycle Bin, when you [delete a session](#deleting-telemetry). **Settings → Telemetry → Games** shows the folder and lets you choose another. New files are read in the background, never while you drive.

![Settings → Telemetry → Games](images/settings-telemetry-games.jpg)

Good to know about ACC's files:
- ACC keeps telemetry only for as many laps as the setup's **Telemetry laps** value (Electronics, at most 99). With folder management enabled, **Settings → Telemetry → Games → Set telemetry laps to 99…** sets 99 in the setups that have fewer, after a backup of the folder. Nothing else changes and the setups get no new version.
- ACC keeps **one file for as long as you stay on a server**, so practice, qualifying and race can be in one file. SetupMan shows each session you drove as its own entry.
- ACC saves a session again and again while you drive, and each save keeps the full data of its **last laps only**. SetupMan puts the saves together and shows every lap once. A lap no save has data for keeps its lap time and is marked **No data**.

**AC EVO** writes MoTeC files too (`Saved Games\ACE\MoTec`), for as many laps as the setup's Telemetry laps value. Layouts of a track are kept apart.

**AC** and **AC Rally** write none, and **LMU**'s own files can't be read, so SetupMan records them: see [AC, AC Rally and LMU telemetry recording](AC-telemetry-recording). In AC Rally a stage counts as a lap: [Rally stages](Rally-stages).

Next to the game's telemetry, SetupMan writes its own small **extra log** (car position, fuel, brake wear and more): see [Brakes and the extra log](Brakes-and-the-extra-log).

## The Telemetry page

**Telemetry** in the top bar starts with your six latest sessions, then every track you drove, each with the circuit's shape, the cars you drove there, sessions, full laps and your fastest lap.

![The Telemetry page: latest sessions and every track](images/telemetry-home.jpg)

- Find a track or car with the search box, show only the tracks of one car, or sort by name, most recent or most laps.
- When more than one game has telemetry, choose the game at the top.
- Colours follow a timing screen: **purple** is the fastest lap, **green** is gaining time, **red** is losing time.

## A track page

A track page starts with the **cars** you drove there, each with its fastest lap. Choose one or more cars to narrow everything below; choose two or more and **Compare fastest laps** puts their fastest laps side by side, even cars of different classes.

Three tabs find a lap:

**Best laps**: every full lap, fastest first, filtered by setup, session type and period, leaving out invalid and pit-lane laps when SetupMan recorded them.

![Best laps on one track](images/telemetry-track-best.jpg)

**Setups**: every setup driven there (per car) with its fastest lap, the gap to the fastest setup and the average of its best five laps. Tick two or more and **Compare fastest laps**.

![Setups on one track, with their fastest laps](images/telemetry-track-setups.jpg)

**Sessions**: the sessions by day (**Go to** jumps to a month). Open one for every lap, its note and the setup you drove.

![Sessions by day](images/telemetry-track-sessions.jpg)

![An opened session: every lap with fuel and track temperature](images/telemetry-session.jpg)

- The session's fastest lap is purple; click a lap time to open it in the [lap analysis](Lap-analysis).
- Sessions SetupMan recorded get their setup automatically (and change along when you correct it). For older sessions, choose the setup in the list.
- A session driven with several setups shows them per stint ("Setup A → Setup B") with a **Setup** column in the lap list; **Change per stint** corrects a stint's setup.
- Tags: **Recorded** (SetupMan was running), **Extra log** (SetupMan's extra log exists).
- **Optimal lap** opens the session's [optimal lap](Optimal-lap) against its fastest lap.
- **Show brake wear and temperatures**: see [Brakes and the extra log](Brakes-and-the-extra-log).

## Deleting telemetry

On a track's **Sessions** tab, **Delete…** shows the files of a session. Confirm, and they go to the Windows **Recycle Bin**. Select laps to keep first: SetupMan cuts them into small files in its own folder, so they stay in Lap analysis (ACC and AC; not AC EVO). Lap times and session reports always stay.

![Deleting the telemetry of a session: the laps to keep, and what moves to the Recycle Bin](images/dlg-delete-telemetry.jpg)

When the Recycle Bin is switched off, too small or too full, or the files are on a network drive, nothing is deleted, because Windows would delete them for good. A deleted session with a copy in your [backup folder](Backups-and-your-data#telemetry-files) can be put back with **Restore telemetry…**.

## Laps that don't count

Laps that are not full laps (out-lap, in-lap, a restart, a cut or being sent back to the pits) are greyed out and not counted. Laps through the pit lane are full laps. How SetupMan decides: [Calculations: telemetry](Calc-Telemetry).

## Reference laps

The **star** makes a lap the **reference lap** for that car on that track (one per car per track). **Fastest vs reference** compares the two in one click. An [optimal lap](Optimal-lap) can be the reference too.
