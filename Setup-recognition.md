# Setup recognition

Laps are only useful when they are stored with the right setup. **ACC does not say which setup is loaded** (it keeps it in memory only), so SetupMan works it out.

## When it looks

- In the pit box, **before your first lap**.
- Again **each time you leave the pits**.

## What it compares (ACC)

What the car reports is compared with your setups for that car and track:

1. the **fuel** in the tank,
2. the **pit menu's tyre pressures**: ACC fills the pit menu from the loaded setup's first pit-stop strategy, so these are a strong clue,
3. **TC, ABS and engine map**,
4. when setups are still equal: the **tyre pressures while the tyres are cold**.

SetupMan knows that people lower pressures on warm days, so a setup still fits when all four pressures are a little lower or higher in line with the server's air temperature (rule of thumb −0.1 psi per °C warmer, at most 0.5 psi).

The exact scoring: [Calculations: setup recognition](Calc-Setup-recognition).

**Tip:** leave the pit strategy as the setup has it until you are out of the pits. Otherwise SetupMan loses its best clue.

## When it isn't sure: Manual setup select

When several setups fit equally well, **Manual setup select** appears under the top bar (and on the Pit stop page) with those setups as buttons. One click sets it.

Before asking, SetupMan tries two tie-breaks:
- the setup you are already driving in this session, if it is among them,
- the setup of your previous session on this car and track (in the last 4 hours).

If it cannot tell at all, the session goes to **Unassigned sessions** on the track page.

## Correcting it

- While driving: the bar under the top bar shows the setup laps are stored with; **Change setup…** corrects it. On track it covers the current stint; in the pits it applies from then on.
- Afterwards: open the session and choose each **stint's** setup, or use **Change setup…** on the setup's Lap times tab.

A setup you chose stays until you load another one. When you leave the pits with different setup values, SetupMan recognises the new setup and the next laps go to it. In a race the setup stays after a pit stop.

## AC

AC reports even less (no electronics in clicks, no pit menu). SetupMan therefore also uses **the setup file the game opened last**. That needs Windows to record when files are opened. **Settings → Games → Setup recognition** shows whether it does. To switch it on: open a Command Prompt as administrator, run `fsutil behavior set disablelastaccess 0`, and reload the page. SetupMan never changes this setting itself, and its own reads never change the last-opened time.

When the opened file doesn't decide, SetupMan compares the start fuel (within 1.5 L), so with several setups on the same fuel you may need to choose. When there is no setup for the track you drive, SetupMan looks at the car's setups of other tracks, and always at AC's `generic` (Any track) folder: the file the game opened decides, or you choose it. Laps driven on another track are kept per track; **Copy setup to this track** makes it a setup of that track.

## AC EVO

AC EVO does not show which setup you opened, not even as an opened file. SetupMan compares **fuel, TC and ABS** with your setups for that car and track. Setups with equal values can't be told apart: use **Manual setup select**.

## LMU

LMU does not report its setup either. SetupMan takes **the setup file LMU opened last**, which needs the same Windows setting as AC (see above). Laps driven before you load another setup stay with the first one.

## AC Rally

AC Rally does not say which setup is loaded: choose it on the session page. A setup is saved for one stage but can be driven on every stage.

## Related

- [Lap times and sessions](Lap-times-and-sessions)
- [Troubleshooting](Troubleshooting)
