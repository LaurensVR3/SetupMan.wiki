# Calculation: telemetry

Used on: the Telemetry pages and Lap analysis.

## Lap times

Lap times come from the game's **lap clock** channel (TIME), which runs from zero at every line crossing. Because the clock keeps running between samples, the crossing is known to the millisecond even at 50 samples per second:

```
lap time = clock just before the crossing + time between two samples − clock just after
```

## Full laps

A game also restarts its lap clock when the car is sent back to the pits or a session restarts, which would give 16-second "laps". A lap is a **full lap** when:

1. the clock restarted at both ends,
2. it is within **3%** of the track's usual length, and
3. the car **turned as far as on a normal lap** there (yaw rate summed over the lap, within 0.05 turns: ±1 turn, or 0 for a figure of eight like Suzuka).

The usual length and turning are the middle of all such laps on that track. Cuts and resets are short or turn the wrong amount. Other laps are shown greyed ("Out-lap", "In-lap", "Not a full lap") and not counted. Laps through the pit lane are full laps.

## Stages

In AC Rally, a stage is a full lap when its **length** fits (within 3% of the usual one); turning is not looked at, because a spin or a slow corner is part of driving a stage. Two runs are compared by the **position along the stage**. A reset to the track is found when the position jumps further than the car could have driven in the real time between readings.

## ACC's saves put together

ACC saves a session **again and again** while you drive, each time the session so far, and names the file after the **save time**. So:

- a session starts at the file name's time minus the file's length,
- files of one car and track that started within 15 s of each other with the same first lap are one session,
- ACC keeps most channels (speed, pedals, tyres) only for its **last laps**: each lap's data is taken from whichever save still has it. A lap no save has data for is **No data**.
- ACC keeps one file for a whole server visit (practice, qualifying, race): each lap goes to the recorded session of its linked lap, so each game session is its own entry.

## Linking to sessions and setups

A file is linked to the recorded session with the most laps of the same time (within 3 ms) completed within 90 s of when the file says. Each lap is then linked to its own recorded lap, which carries the setup of its stint.

## Distance and alignment

Laps are compared **along the distance** from the line: speed integrated over time. Each lap is stretched to the length of the first lap, so corners line up even when one lap took a wider line.

## Time difference

At every point along the lap: the time the second lap took to get there − the time the first lap took. Rising = losing time (red), falling = gaining (green).

## Track map

From the extra log's **car position** when it exists ("Map from car position"); a rally stage always uses it. Otherwise calculated from speed and yaw rate, never mirrored.

## Turns and their reasons

- **Official numbers** come from a numbered Wikimedia Commons map of each track, fitted once onto SetupMan's own driven line.
- Without an official map: corners are found from the first lap's speed (drops and rises of at least 12 km/h).
- **Time per turn**: the change in time difference across the turn.
- **Reasons** shown when they explain the gain or loss: **braking point** (at least 8 m earlier or later), **minimum speed** (at least 2 km/h), **exit or top speed** (at least 3 km/h). Otherwise "No single cause: see the graphs".

## Brake wear over a session

From the extra log: each wheel's pad and disc life at the end of every lap. **Per lap** leaves out laps through the pit lane; **per hour** counts all driving time.
