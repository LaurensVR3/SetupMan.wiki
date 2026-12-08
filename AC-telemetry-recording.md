# AC, AC Rally and LMU telemetry recording

Assetto Corsa and AC Rally write no telemetry files of their own, and Le Mans Ultimate writes them in a format SetupMan can't read. So SetupMan **records it** while you drive, and does the same for iRacing, RaceRoom and AMS2 ([more about those](iRacing-RaceRoom-and-AMS2)), into MoTeC files in the same format as ACC's. Everything on the Telemetry pages then works as it does for ACC: lap lists, lap analysis, track maps, turns and data packs. The files also open in MoTeC i2.

![The Telemetry page with the sessions SetupMan recorded in AC](images/telemetry-ac.jpg)

## What is recorded

**50 readings per second**, with ACC's channel names:

- lap or stage clock, speed, throttle, brake, clutch, gear, engine speed,
- steering (the games report the steering input in %, not the wheel angle, so it is its own channel "Steering"),
- TC, ABS, lateral and longitudinal G, yaw rate,
- per wheel: suspension travel, brake temperature, tyre pressure, tyre core temperature.

Next to it, SetupMan writes the [extra log](Brakes-and-the-extra-log). In AC it adds car position, fuel, lap position, pit lane, heading, pitch and roll, ride height, air and track temperature, brake bias, wheel slip and tyre wear. In AC Rally it adds car position, position along the stage, pitch and roll, wheel load, slip and temperatures.

AC has no lap-valid flag, slip angle, brake pressure or brake wear. AC Rally has no fuel use or tyre wear. For LMU the channels and the extra log are listed on [Le Mans Ultimate](Le-Mans-Ultimate#telemetry); it needs LMU's **Enable Plugins** setting.

## Files

- One file per recorded session (AC and LMU), or one per finished stage (AC Rally), in `%APPDATA%\SetupMan\telemetry\recorded`, named like ACC's files (track, car, laps, time).
- **AC** saves after any new lap in the pits and menus, and while driving once the recording has grown by a quarter, so a long race is not written again and again. If SetupMan or the PC stops, you lose at most what came after the last save.
- **AC Rally** saves when you reach the finish. A stage you restart or leave is not kept.
- About **20 MB per hour** of driving.
- Not in a SetupMan backup; enable **Telemetry files** for the game under Settings → Backups & bin to copy them too.

Sessions appear on the Telemetry page **after you finish driving** (SetupMan doesn't read telemetry while you drive). Choose the game at the top of the page.

## Exact lap times

Samples sit on an exact real-time grid (a pause keeps running with the car standing still), and the lap clock is corrected with the game's own lap time. So lap times in the files match the Lap times tab to the millisecond, and each lap links to the setup you drove.

## Switching it off

**Settings → Telemetry → Games → Record telemetry** for each game. The switch covers both the recording and the extra log.
