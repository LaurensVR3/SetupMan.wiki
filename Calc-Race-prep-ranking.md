# Calculation: race prep ranking

Used on: Race prep, "Your setups, best match first".

## The order

Setups are sorted by these steps; each step only decides between setups that are equal on the steps before it.

1. **Session**: setups made for the chosen session (Q, R or Endurance, from the name) first.
2. **Tyres**: on clean laps at a similar temperature (within ±3 °C of the expected temperature), was the average tyre temperature in the window?
   - window: **dry 85 to 90 °C**, **wet 60 to 75 °C**
   - in the window first, not known next, too hot or too cold last
3. **Temperature in the name**: the closest to the expected temperature (air or track, as you chose).
4. **Outright average lap time** at a similar temperature (no fuel correction).
5. **Closest to the tyre aim**: the middle of the window (87.5 °C dry, 67.5 °C wet); for stints of 30 minutes or less the upper end (89 °C dry, 72 °C wet), because a short stint cares less about wear and gains a faster out-lap.
6. Then name temperature, best lap, newest.

A setup's lap time and tyres only count from **3 clean laps**; with fewer it says "Only 2 clean laps … too few to judge".

## Tyre temperature per lap

The average of the game's tyre core temperature (what the HUD shows) over each lap outside the pits, recorded live. For laps recorded before this was added, it is filled in once from ACC's MoTeC files.

## The pressure hint

Every setup with an air temperature in its name gets a hint such as "Pressures −0.2 psi on all four tyres for 29 °C air", using the rule of thumb **−0.1 psi per °C warmer air**. It is shown when the expected temperature is the air temperature. For a proper adjustment based on your own setups, use [Adjust for another temperature](Adjusting-for-temperature).

## Each setup says why

The reasons under each setup are exactly the steps above: "Race setup · Made for air 20 °C, track 26 °C (1 °C off) · Tyres 87 °C: in the window · 1:41.7 average · Pressures +0.1 psi on all four tyres for 19 °C air".
