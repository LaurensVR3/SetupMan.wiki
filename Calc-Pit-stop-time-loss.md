# Calculation: pit stop time loss

Used on: Fuel calculator (Time lost per pit stop), Race prep.

## Measuring a stop

SetupMan measures stops from your recorded laps:

1. A **stop** is one or two laps through the pit lane that come straight after a lap on track and are followed straight away by a normal lap. Laps out of the garage (with a break before them) and leaving the pits at the start of a session don't count. Whether the pit laps were valid doesn't matter.
2. **Loss** = the time of those laps − as many **normal laps** of the same session. A normal lap is the median of the session's valid laps outside the pit lane (all such laps when fewer than two are valid).

## Two parts: pit lane and standing still

From the session's [extra log](Brakes-and-the-extra-log), SetupMan also measures how long the car **stood still** in the pit lane (moving less than 2 cm, spans of 2 s or more, between the start of the in-lap and the end of the out-lap). Then:

```
pit lane       = loss − standing time        (the same at every stop)
standing still = depends on the stop (tyres, fuel, repairs)
```

Each part is the **median** over the stops of the same **class** on that track; when there are none, of the stops with **any car** on that track (the pit lane is the same for every car). Stops without an extra log count only in the total.

## What is planned

You don't plan for damage before a race. So Race prep and the fuel calculator plan a stop as:

```
time lost = measured pit lane + planned standing time
```

The planned standing time is **Settings → Games → Pit stop: standing still**, **30 s** by default (tyres and fuel, no repairs). The standing time you measured, repairs included, is shown next to it for information. Without a measured standing time, the measured loss as a whole is used. Without any measured stop, the value you typed in is used.

### Example

Practice stop: 71.6 s lost, 32.0 s standing (tyres only). Race stop: 76.8 s lost, 36.8 s standing (fuel and a small repair).
- Pit lane: (71.6 − 32.0) and (76.8 − 36.8) → median **39.8 s**.
- Planned: 39.8 + 30 = **69.8 s** per stop.

Damage repair makes a stop longer: with damage, plan for about one lap less.
