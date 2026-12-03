# Lap times and sessions

While a game runs, SetupMan records every lap (in AC Rally every stage) you drive: lap time, whether it was valid (ACC, AC EVO and LMU), fuel used, air and track temperature, hot tyre pressures and tyre temperatures. No setting is needed; it starts when you drive.

## Lap times tab of a setup

![The Lap times tab: best and average lap, fuel per lap, lap time against track temperature](images/setup-laps.jpg)

- **Best lap** and **average lap**: the average only counts clean laps (valid, no pit stop, no out-lap or in-lap).
- **Fuel per lap**: measured from your laps.
- **Lap time and track temperature**: every clean lap as a dot, so you see at which temperatures the setup is fast.
- **Sessions**: every session driven with this setup, how the setup was decided ("recognised by SetupMan" or "set by you"), and **Change setup…** to move a session to another setup.
- **Telemetry with this setup**: links to the telemetry of those sessions.

## The session report

Click a session for its report.

![A session report: summary, stints and every lap](images/session-report.jpg)

- **Summary**: laps, best, average of clean laps, consistency (standard deviation), fuel per lap, driving time, track and air temperature, average hot tyre pressures.
- **Stints**: the parts between pit stops, each with its own setup. Every run out of the pits or the garage is a stint of its own: it starts with an out-lap and ends with an in-lap (or a return to the garage). Laps recorded before 1.0.10 are split by a guess from the pit laps. Swapped setups in the pits? Choose each stint's setup here; its laps move along.
- **Fuel**: litres in the tank and fuel used per lap, as a graph.
- **Laps**: every lap with time, gap to the best, fuel used, temperatures and hot pressures per tyre. Out-laps and in-laps are marked.

## Unassigned sessions

When SetupMan can't tell which setup you drove, the session appears under **Unassigned sessions** on the track page. Choose the setup there. See [Setup recognition](Setup-recognition).

## When does a session start and end?

A session starts when you go on track and ends when you leave the server or the game goes back to its main menu; the game can stay open. If SetupMan restarts during a session (for example after an update), it continues the same session when car, track and session type are the same and the game wasn't restarted.

## Related

- [Setup recognition](Setup-recognition)
- [Telemetry overview](Telemetry-overview)
