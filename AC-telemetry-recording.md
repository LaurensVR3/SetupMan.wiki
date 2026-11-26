# AC telemetry recording

> **Coming in the next release** (after 0.25.0), and still to be tested on track. See [Help test SetupMan](Help-test-SetupMan).

Assetto Corsa writes no telemetry files of its own. So SetupMan **records AC's telemetry itself** while you drive, into MoTeC files in the same format as ACC's. Everything on the Telemetry pages then works for AC as it does for ACC: lap lists, lap analysis, track maps, turns and data packs. The files also open in MoTeC i2.

![The Telemetry page with the AC choice (example data)](images/telemetry-ac.jpg)

## What is recorded

**50 readings per second**, with ACC's channel names:

- lap clock, speed, throttle, brake, clutch, gear, engine speed,
- steering (AC reports the steering input in %, not the wheel angle, so it is its own channel "Steering"),
- TC, ABS, lateral and longitudinal G, yaw rate,
- per wheel: suspension travel, brake temperature, tyre pressure, tyre core temperature.

Next to it, AC gets the [extra log](Brakes-and-the-extra-log) with car position, fuel, lap position, pit lane, heading, pitch and roll, ride height, air and track temperature, brake bias, wheel slip and tyre wear. AC has no lap-valid flag, slip angle, brake pressure or brake wear.

## Files

- One file per recorded session, in `%APPDATA%\SetupMan\telemetry\recorded\ac`, named like ACC's files (track, car, laps, time).
- Saved **after every lap and when the session ends**; each save replaces the one before. If SetupMan or the PC stops, you lose at most the current lap.
- About **20 MB per hour** of driving.
- Not included in full backups, like the game's own MoTeC files.

AC sessions appear on the Telemetry page **after you finish driving** (SetupMan doesn't read telemetry while you drive). Choose **AC** at the top of the page.

## Exact lap times

Samples sit on an exact real-time grid (a pause keeps running with the car standing still), and the lap clock is corrected with AC's own lap time. So lap times in the files match the Lap times tab to the millisecond, and each lap links to the setup you drove.

## Switching it off

**Settings → Telemetry → Assetto Corsa → Record telemetry**. The switch covers both the recording and the extra log.

## To be checked on track

AC's shared memory layout comes from Kunos' documentation and was not yet checked in a live session. Please check: the steering direction, the signs of lateral G and yaw rate (the track map should not be mirrored), and that lap times match. Details: [Help test SetupMan](Help-test-SetupMan).
