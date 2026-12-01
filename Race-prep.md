# Race prep

**Race prep** (top bar, or the button on a track page) answers "which setup tonight, and how much fuel?".

![Race prep: your setups ranked, with the fuel plan](images/race-prep.jpg)

## Using it

1. Choose game, car, track and session (Qualifying, Race, Endurance), the length, mandatory stops and the expected temperature.
2. Say whether the temperature is the **air** or the **track** temperature. SetupMan compares it with the same temperature in your setup names (`3040` = air 30 °C, track 40 °C).
3. Your setups are ranked, best match first. Each one says why it is ranked there: "Race setup · Made for air 20 °C, track 26 °C (1 °C off) · No laps recorded · Pressures +0.1 psi on all four tyres for 19 °C air".
4. Pick one. The right side shows the **fuel plan** and, with folder management, **Show in the game** or **Show only this one** puts it in the game's list in one click.

Your choices are remembered, also for other devices.

## How setups are ranked

In short: first setups made for that session, then setups whose tyres stayed in the temperature window on clean laps at a similar temperature, then the temperature in the name, then your fastest average lap. Setups with fewer than 3 clean laps are "too few to judge".

The full order: [Calculations: race prep ranking](Calc-Race-prep-ranking).

## The fuel plan

For the chosen setup, Race prep plans fuel from **its own recorded laps** where possible (else your laps on that track), with the safety margin and tank size from the [fuel calculator](Fuel-calculator).

A pit stop is planned as:
- the **drive through the pit lane**, measured from your own recorded stops on that track (cars of the same class first, else any car),
- plus a planned **standing time** for tyres and fuel without repairs (Settings → Games → **Pit stop: standing still**, 30 s by default).

Drive one full stop with SetupMan running and the pit lane is known. **How this is calculated** shows every step:

![How this is calculated: every step of the fuel plan](images/prep-explained.jpg)

Details: [Calculations: fuel](Calc-Fuel) and [Calculations: pit stop time loss](Calc-Pit-stop-time-loss).

## Low Fuel Motorsport

With your LFM ID in **Settings → External platforms**, Race prep shows your next LFM race: track, start time, session lengths, mandatory stops and the server's weather settings exactly as LFM sets them (for ACC: air temperature, cloud level, rain and randomness). These are settings, not a forecast; the link to the ACC weather simulator shows what weather they can give.

![Settings → External platforms](images/settings-platforms.jpg)

- Any other race can be shown by its race number.
- **Next race in series** replaces a race with the one after it; **Remove** takes it off the list.
- A race you signed off from on LFM is no longer shown; **Refresh** after signing up or off.
- **Prepare for this race** fills in Race prep: your car from the entry list, the track, the race length, mandatory stops and, when set to air temperature, the server's temperature.

## On a phone

Race prep works on a phone too (see [Other devices and network](Other-devices-and-network)).

![Race prep on a phone](images/race-prep-phone.jpg)
