# Calculation: fuel

Used on: Fuel calculator, Race prep. All amounts are **whole litres, rounded up**.

## Race

```
time driving = race length − stops × time lost per stop
laps         = time driving ÷ average lap, rounded up
```

The pit stop time is taken off because time in the pits is not spent driving laps.

**Without stops:**
```
fuel = (laps + formation lap) × fuel per lap + safety margin, rounded up
```

The formation lap is 1 for a full one, the part you drive for a short one (30% unless measured), or 0 for none.

Example: 45 min, 1:45.0, 3.2 L per lap, 2 L margin → 2700 s ÷ 105 s = 25.7 → **26 laps**; (26 + 1) × 3.2 = 86.4 + 2 = 88.4 → **89 L**.

**With stops:** the laps are split over the stints in **whole laps** (never half a lap of extra fuel), as evenly as possible, with the extra lap(s) in the later stints.

```
start fuel = (laps of stint 1 + formation lap) × fuel per lap + safety margin, rounded up
each stop  = laps of that stint × fuel per lap, rounded up   (the safety margin is still in the tank)
```

Example: 60 min, 1 stop, 70 s lost, 1:41.7, 2.66 L per lap, 2 L margin:
1. Time driving: 3600 − 70 = 3530 s.
2. Laps: 3530 ÷ 101.7 = 34.7 → **35 laps** = 17 + 18.
3. Start: (17 + 1) × 2.66 + 2 = 49.9 → **50 L**.
4. Stop 1: 18 × 2.66 = 47.9 → **48 L**.

**Pit window** (optional): the stop is placed inside the minutes the rules allow. A stop that would be too early moves to the first lap after the window opens, one that would be too late to the last lap before it closes; the remaining laps are spread evenly.

**Warnings** appear when the start fuel or a stint (plus the margin) is more than the tank holds.

The race uses your **average** lap; qualifying uses your **best** lap.

## Qualifying

```
laps = qualifying length ÷ best lap, rounded up   (out-laps included)
```

- Under **12 minutes**: one run, 1 out-lap + flying laps.
- **12 minutes or longer**: two runs, each with an out-lap; the second run gets the extra flying lap.
- No in-lap: you return to the garage after the last flying lap.

```
fuel per run = (1 out-lap + flying laps) × fuel per lap, rounded up
```

Example: 15 min, 1:44.0, 3.2 L → 900 ÷ 104 = 8.7 → 9 laps → 2 runs, 7 flying laps = 3 + 4. Run 1: 4 × 3.2 = 12.8 → **13 L**. Run 2: 5 × 3.2 = 16 → **16 L**.

## Where the inputs come from

| Input | Source |
|---|---|
| Average and best lap, fuel per lap | Your recorded clean laps on that car and track (**Use my recorded numbers**), or typed in. In Race prep: the chosen setup's own laps where possible. |
| Time lost per stop | Measured from your stops: see [Pit stop time loss](Calc-Pit-stop-time-loss) |
| Safety margin | 2 L unless you change it (per car and track) |
| Tank size | Typed in (optional); during a race the Pit stop page gets it from ACC |
