# Pit stop advice

During a session in ACC, AC or AC EVO, the **Pit stop** page in the top bar shows what to set in the pit menu for the next stop: **fuel to add** and **tyre pressures per tyre**.

- It fits one phone screen without scrolling.
- It updates by itself, so it can stay open on a phone, tablet or second screen (see [Workflow: pit stop advice on a tablet](Workflow-Pit-stop-advice-on-a-tablet)).
- A value shown in **green** is already set in the pit menu.
- **How this is calculated** explains the numbers.
- SetupMan does not change the pit menu itself: enter the values in the game.

![The Pit stop page late in the first stint of a one-hour race at Imola (values of a recorded race)](images/pit-stop-race.jpg)

![The same on a phone](images/pit-stop-phone.jpg)

Outside a session the page says so:

![The Pit stop page outside a session](images/pit-stop.jpg)

## Fuel to add

The average fuel use and lap time of your **last 5 valid laps** (out-laps and in-laps not counted) give the laps still to go and the fuel needed to finish, including the safety margin from the fuel calculator (2 L unless set otherwise). The advice is marked **provisional** until 3 valid laps are recorded.

## End of a timed race

A timed race ends when the **leader** crosses the line after the clock has run out, and you finish at your next crossing. That can be **one lap more** than your own clock suggests, for example when the leader starts another lap just before zero and you cross just after.

In ACC, SetupMan follows the leader through **ACC's broadcasting connection** (the one timing tools use, set in `Documents\Assetto Corsa Competizione\Config\broadcasting.json`, which SetupMan only reads). Without it, or in AC, the laps are counted as if you lead, marked **(if you lead)**.

## Stint plan

Nothing needs to be chosen during the race:
- With a **race (R)** setup the fuel is split evenly over the stops still needed.
- With an **Endurance** setup every stint is as long as the tank and the server's maximum stint time allow, and the last two stints are equal.
- Extra stops are planned when one stop can't add enough fuel.

The tank size and maximum stint time come from ACC during the race.

## Tyre pressures

The **average hot pressure** of each tyre over the **last 3 laps** is compared with the target: **27.0 psi on dry tyres, 30.0 psi on wets** (Settings → Games). The difference is added to the **cold pressures the current tyres were fitted with**. Changing the pit menu does not change the advice; a value that matches the pit menu turns green.

![Settings → Games: target pressures and pit stop standing time](images/settings-games.jpg)

## AC

AC does not report its pit menu, mandatory stops, maximum stint time or rain tyres. The page then shows the **pressure change per tyre** instead of the value to set, and plans only the stops that fuel requires. Set the target pressures for your AC car in Settings → Games.

The exact formulas: [Calculations: pit stop advice](Calc-Pit-stop-advice).
