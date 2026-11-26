# Help test SetupMan

SetupMan is tested on one sim rig with ACC. Everything else needs players. A short test on your PC is the fastest way to move a feature forward. This page lists the tests that matter most **right now**, most important first.

## How to report

1. Do one of the tests below (most take 10 to 20 minutes).
2. Send a **[test report](https://github.com/LaurensVR3/SetupMan/issues/new?template=3-test-report.yml)**: which test, your SetupMan version (Settings → About), your game version, what you saw.
3. Attach `%APPDATA%\SetupMan\setupman.log` if something was off; it shows what SetupMan saw. Screenshots of the game's screens help a lot.

A value that differs from the game? Use the **[values report](https://github.com/LaurensVR3/SetupMan/issues/new?template=2-values.yml)** instead. Questions: [Discussions](https://github.com/LaurensVR3/SetupMan/discussions).

---

## Priority 1: Assetto Corsa on track

AC's live data was built from Kunos' documentation and has **never been driven with**. This is the biggest gap.

### 1a. Program name (2 minutes)
While AC runs, open Task Manager → Details and note the program name (expected `acs.exe`). SetupMan only knows AC runs from this name.

### 1b. Laps and setup recognition (15 minutes)
1. Check Settings → Games → AC → Setup recognition says Windows records when files are opened (see [Setup recognition](Setup-recognition#ac)).
2. Load a setup in AC, drive a few practice laps.
3. Check: the top bar says **Driving** on track; the setup's **Lap times** tab shows the laps with plausible lap times, fuel, temperatures and tyre pressures; the setup was recognised; the **Pit stop** page fills in.

### 1c. Changing AC values (10 minutes)
With folder management on, change a few values in SetupMan (one below zero, for example camber), then check them on AC's setup screen.

### 1d. AC values in real units (10 minutes)
Open an AC setup in SetupMan and compare camber, toe, caster, ride height, brake bias and wheel rate with AC's setup screen.

### 1e. AC telemetry recording (next release, 15 minutes)
See [AC telemetry recording](AC-telemetry-recording). Drive a few laps, leave the session, then check:
- the Telemetry page shows **AC**, with your session and laps,
- the lap times match the Lap times tab,
- in Lap analysis: speed, pedals, gear and engine speed look right; **Steering** goes negative to the left (or tell us it's the other way),
- the track map is **not mirrored**, and lateral G is positive in the same corners as in ACC,
- no frame rate drop compared to driving without SetupMan.

## Priority 2: AC EVO and AC Rally setup values

The setting names for AC EVO are SetupMan's best reading of a file that doesn't name its settings. AC Rally was built from a single save file.

1. Open a few setups in SetupMan.
2. Compare every value and its name with the game's setup screen.
3. Report anything that is named wrong, in the wrong place, or has a different value ([values report](https://github.com/LaurensVR3/SetupMan/issues/new?template=2-values.yml)).

## Priority 3: ACC in a real race

ACC is rig-tested, but these newer parts need more races:

### 3a. Timed race end (one timed race)
In a timed race, watch the **Pit stop** page near the end. When the leader starts an extra lap just before zero, the laps to go and fuel should count that lap. The page should not say "(if you lead)" unless you lead. Report what it showed against what happened.

### 3b. Pit stop advice through a race with a stop
- Fuel to add matches what you actually needed (report the spare fuel at the finish).
- The advised pressures stay put when you change the pit menu, and turn green when matched.
- After the stop, Race prep and the fuel calculator show the measured pit lane time and standing time.

### 3c. Setup changes between sessions
Practice with setup A, go to the garage, load setup B, drive out. The top bar should name B (or offer it in Manual setup select).

## Priority 4: Telemetry and sharing

### 4a. 3D track view
Open a lap driven with SetupMan running in Lap analysis → Track → **3D**. The line should follow your real line (inside at the apex, wide on exit) and the marker should move with the graph cursor. Report tracks where the track doesn't sit on the map.

### 4b. Data packs between two PCs
Make a data pack with a setup and its fastest lap on one PC; import it on another. The setup and lap should show **External** with your initials, and the lap should open in Lap analysis. Also try opening a pack's lap in **MoTeC i2**.

### 4c. Brakes over a long stint
After a stint of 10 laps or more, **Show brake wear and temperatures** on the session: pad life should go down a little every lap on all four wheels, fronts faster than rears.

## Priority 5: Your PC

### 5a. Frame rate
Drive with and without SetupMan running (same car, track and replay of your lap if you like). Report any frame rate difference, with your CPU and GPU.

### 5b. Phone or tablet
Enable network access and open the Pit stop page on a phone during a session. It should keep updating. Report your router or DNS setup if `setupman.lan` doesn't work.

### 5c. First start on a fresh PC
Download SetupMan on a PC that never had it: did it find your games and folders by itself? Any Windows warning that the [install guide](https://github.com/LaurensVR3/SetupMan/blob/main/docs/INSTALL.md) doesn't explain?

---

Thank you. Every report is read, and most lead to a fix in the next version.
