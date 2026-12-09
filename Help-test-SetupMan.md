# Help test SetupMan

SetupMan is driven every day on the developer's sim rig: ACC (also in online races), AC, AC EVO, AC Rally and Le Mans Ultimate, with more than 500 laps, 900 setups and 1,200 telemetry files behind it. What one rig can't show is how it does on **your** PC, with your cars, tracks, mods, graphics card and OBS. iRacing, RaceRoom and AMS2 are waiting for their first drivers. Ten minutes and a short report help, **also when everything works**.

This page lists what helps most, most important first. Pick whatever fits what you drive anyway.

## iRacing, RaceRoom and AMS2, new in 1.0.13

These were added without the games at hand (see [iRacing, RaceRoom and AMS2](iRacing-RaceRoom-and-AMS2)). Any drive helps:
- While the game runs, Task Manager → Details: which program name does it have? SetupMan looks for `iRacingSim64DX11.exe`, `RRRE64.exe` and `AMS2AVX.exe`.
- Are your setups there, under the right car and track? iRacing: click **Export** in the garage after saving; do the values in SetupMan match the garage? AMS2: set **Options → System → Shared Memory** to **Project CARS 2** first, then save two setups for one car and track during a session: do both appear there, and do their file names share the start and the end?
- Drive three laps, one into the pits: does the top bar say **Driving**, are the laps there with the game's lap times, is a lap with a cut or incident invalid, and is the setup you drove named?
- Pit stop page: does the fuel match the car? AMS2: does the brake bias match the in-car display, and the time left in a timed session?
- Telemetry: do speed, pedals, gear and the track map look right in Lap analysis?

## Le Mans Ultimate, new in 1.0.10

LMU was added last and has been driven with only a few cars. Switch on **Settings → Gameplay → Enable Plugins** first and restart LMU (see [Le Mans Ultimate](Le-Mans-Ultimate)).
- Are your setups there, per car and track, with the values the garage shows?
- Change a value in SetupMan (folder management on) and load the setup in LMU: is the change there, and does the value SetupMan showed next to the step match the garage?
- Drive an out-lap, a few laps and an in-lap: are all laps there, the out-lap and in-lap marked, and a lap with a cut marked invalid?
- Is the setup you drove named, and do speed, pedals, gear and the track map look right in Lap analysis?

## Video telemetry, new in 1.1

Tested with ACC and AC Rally on one PC (NVIDIA, a 5120 × 1440 screen). Set it up as described in [Video telemetry](Video-telemetry), then:
- Drive three laps in Automatic mode: did the recording start when you left the pits and stop in the pit box? Is every lap in **Lap analysis → Video**?
- **Game only** with the Source Record plugin: is the video only the game, at full size, with sound? While you stream too?
- **Mark the lap timer** once: do the next recordings sync by themselves (the game's timer and SetupMan's lap time on the picture agree)?
- Which game, graphics card (NVIDIA, AMD, Intel), screen size and OBS version did you use? Did the frame rate drop while recording?

## How to report

1. Do one of the tests below.
2. In SetupMan: **Settings → About → Feedback → Send a test report**, or open the [test report form](https://github.com/LaurensVR3/SetupMan/issues/new?template=3-test-report.yml) here. Tick what you tried and worked, and say what didn't.

   ![Settings → About: the feedback buttons and the log](images/settings-about.jpg)

3. Attach `setupman.log` if something was off (Settings → About → **Open log folder**): it shows what SetupMan saw. Your Windows user name, computer name, network addresses and network folders are left out; your setup names are in it.

A value, limit or name that differs from the game? Use the **[values form](https://github.com/LaurensVR3/SetupMan/issues/new?template=2-values.yml)**, one per car. Questions: [Discussions](https://github.com/LaurensVR3/SetupMan/discussions).

---

## 1. First start on your PC (5 minutes, every game)

Download SetupMan on a PC that never had it.
- Did it find your games and setups folders by itself?
- Did Windows or your browser warn about something the [install guide](https://github.com/LaurensVR3/SetupMan/blob/main/docs/INSTALL.md) doesn't explain?
- Is every car and track named as you know it? Mods too?

## 2. Values and limits of your cars (5 minutes, no driving)

Open a setup of a car you know and put the game's setup screen next to it.
- Are the **values** and their names the same?
- Point at a number: are the **limits** the ends of the game's slider? Do − and + take the game's steps?
- For AC Rally, look at the upper end of **camber** in particular.
- Orange means outside the limits. Is anything orange that the game itself saved?

How limits work per game: [Setup pages and values](Setup-pages-and-values#limits).

## 3. A changed setup in the game (5 minutes, no driving)

**Back up first**: Settings → Backups & bin → that game → **Back up setups folder**.
- ACC, AC, AC EVO, LMU: with [folder management](Folder-management) on, change a value, save, and check it on the game's setup screen.
- AC Rally: close the game, change a value, select **Write to AC Rally**, start the game and check it.

## 4. Laps and setup recognition (10 minutes of driving)

- The top bar says **Driving** on track, and names your setup or offers **Manual setup select**.
- The setup's **Lap times** tab shows your laps with the right times, fuel and temperatures.
- AC: is the recognition allowed by Windows (Settings → Games → Setup recognition)?
- AC EVO: use setups with a different fuel, TC or ABS, because SetupMan goes by the values.

## 5. Rally stages (one stage)

Drive a stage of AC Rally to the finish; see [Rally stages](Rally-stages).
- Is it on the Telemetry page with the right time?
- Open it in **3D**: does it lie on the real road? If SetupMan can't find it, does **Location…** with a village or coordinates work?
- Were you reset to the track? Is there a round arrow where it happened, and none where it didn't?
- Drive it twice and compare: do the same corners line up?

## 6. Modded tracks and street circuits in 3D (AC, one clean lap)

Open a lap on a modded track in 3D. A circuit or street circuit (Macau, Pau, Monaco) that exists in real life should find its place by itself, or after **Location…**. Street circuits have only been tried with a simulated drive. Tell us the mod's name, and what it did.

## 7. Telemetry

- **Optimal lap** (new in 1.1.5): on a track page, tab Sessions, press **Optimal lap** on a session with ten or more laps. Does it come out between your best lap and the best sectors added up? Do the joins (dots) sit on calm stretches? With older ACC laps without a car position too.
- **AC, AC Rally and LMU** are recorded by SetupMan: do speed, pedals, gear and steering look right? Is the track map mirrored?
- **AC EVO** and **ACC**: are all your sessions there, with the right laps and setups?
- Open a file in **MoTeC i2**. Does it look the same there?

## 8. A real race

- **Pit stop page** through a race with a stop: was the fuel right (tell us the litres left at the finish)? Do the advised pressures stay put when you change the pit menu?
- **Timed race**: when the leader starts an extra lap just before zero, did the laps to go count it? It should not say "(if you lead)" unless you lead.
- **LFM**: do the start time and sessions match the LFM page, also for a race in another time zone?
- **Endurance**: driver stints, several stops, a damaged car.

## 9. Backups

- Choose a **backup folder** (OneDrive, NAS, USB) and **Back up now**.
- **Download complete ZIP**, and restore it on another PC or after removing a setup.
- Delete the telemetry of a session you don't need and put it back with **Restore telemetry…**.

## 10. Data packs between two PCs

Make a pack with a setup and its fastest lap; import it on another PC. It should carry the **External** badge with your initials, open in Lap analysis and count nowhere as that person's own lap.

## 11. Your PC

- **Frame rate** with and without SetupMan, in particular in VR and on three screens. Tell us your processor and graphics card.
- **Phone or tablet**: the Pit stop page on Wi-Fi during a session. Does it keep updating?
- **Windows 10**, and Windows in another language.

---

Thank you. Every report is read.
