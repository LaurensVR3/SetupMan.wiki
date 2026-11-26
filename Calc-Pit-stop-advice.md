# Calculation: pit stop advice

Used on: the Pit stop page during a session.

## Fuel to add

1. **Fuel per lap** and **lap time**: the average over your **last 5 valid laps** that are not out-laps, in-laps or laps with a stop. With fewer than 3 such laps the advice is marked **provisional**.
2. **Laps to go**:
   - lap race: the laps left in the session,
   - timed race: the current lap plus every lap started before the clock reaches zero, and see [timed race end](#timed-race-end) below.
3. **Fuel needed** = laps to go × fuel per lap + safety margin (the fuel calculator's margin for that car and track, 2 L by default).
4. **Fuel to add** = fuel needed − fuel in the tank, rounded up to whole litres, spread over the stops still needed (see [stint plan](#stint-plan)).

## Timed race end

A timed race ends when the **overall leader** crosses the line after the clock has run out; every other car finishes at its next crossing. That can be a lap later than your own first crossing after zero.

In ACC, SetupMan reads the leader from ACC's **broadcasting connection** (on the same PC, read only, one update a second, only during a timed race):
- Leader already finished → you finish this lap.
- Otherwise the leader's finishing crossing is worked out from its position on the lap and its last clean lap time (else best lap, kept within 0.5 to 1.5 times your lap time, for cars of other classes). You finish at your first crossing after it.

When you lead, in practice and qualifying, without the connection, or in AC: the laps are counted from your own first crossing after zero, marked **(if you lead)**.

## Stint plan

- **Race (R) setup**, or setup not recognised: **equal stints**, the fuel still needed split evenly over the stops still needed.
- **Endurance setup**: the **longest stints** the tank and the server's stint limit allow, with the **last two stints equal**.
- **Stops needed** = the mandatory stops left, or more when one stop can't add enough fuel.

The tank size and the server's maximum stint time come from ACC during the race, so nothing needs to be saved per car or track. A setup counts as Endurance when one stint is longer than the Endurance setting (Settings → Games, 90 minutes by default), or when you set it per setup.

## Tyre pressures

```
pressure to set = cold pressure the current tyres were fitted with + (target − hot average)
```

- **Hot average**: the average hot pressure of each tyre over the **last 3 laps** that are not out-laps, in-laps or stops, on the tyres now fitted.
- **Target**: 27.0 psi on dry tyres, 30.0 psi on wets (Settings → Games).
- **Cold pressure**: the session's first pressure reading, replaced when you leave the pits on new tyres (the car's pressures then equal the pit menu's within 0.3 psi) or when the tyres are cold again (after the garage).
- Rounded to 0.1 psi. A change of 0.1 psi cold gives about 0.1 psi hot, so the difference is added one to one.

Because the base is the cold pressure on the car, **changing the pit menu doesn't move the advice**; a pit menu value that matches turns green.

### Example

Fitted with 25.8 psi cold on the front left, hot average 27.4 psi, target 27.0 → 25.8 + (27.0 − 27.4) = **25.4 psi**.

## AC

AC doesn't report its pit menu, so the page shows the change per tyre (here −0.4 psi) instead of the value to set. AC also doesn't report mandatory stops, maximum stint time or rain tyres: only the stops fuel requires are planned.
