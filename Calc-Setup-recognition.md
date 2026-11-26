# Calculation: setup recognition

Used on: lap recording, the bar under the top bar, Manual setup select.

## When

When a session starts (in the pit box, before the first lap) and every time the car leaves the pits. A setup you chose by hand is never overridden in that session until you load different values.

## ACC: points per setup

Each setup of that car and track gets points for what matches the car:

| Clue | Points |
|---|---|
| Fuel in the tank within 1.5 L of the setup's fuel | +3 |
| Pit menu tyre pressures equal the setup's first pit-strategy pressures (all four, to 0.1 psi) | +3 |
| The pit strategy's fuel to add is above 0 and matches the pit menu (within 0.5 L) | +1 |
| TC matches | +1 |
| ABS matches | +1 |
| Engine map matches | +1 |

The setups with the most points are the candidates. One = recognised. Several = equally likely.

### The temperature rule

People lower tyre pressures on warmer days. Each setup's air temperature comes from its name (per-author rules; a range counts as its middle). The expected shift is:

```
shift = −0.1 psi per °C the server's air is warmer than the setup's (+0.1 per °C cooler), at most ±0.5 psi
```

A setup's pressures still fit when the car's pressures are the setup's pressures shifted by **the same whole number of clicks on all four tyres**, from none up to the rule's shift plus one click either way. Without a temperature in the name, only exact pressures fit.

### Tie-breaks, in order

1. **Cold tyre pressures**: while the tyres are still cold, the car's pressures compared with each setup's (with the temperature rule). Only a tie-break, since pressures rise in the pit lane.
2. **The setup already being driven** in this session, if it is among the candidates.
3. **The setup of your previous session** on this car and track, started in the last 4 hours, if it is among them.
4. Still several: **Manual setup select** offers them. None at all: the session goes to Unassigned sessions.

### Example

Air 29.5 °C on the server. Setup "ABC R 2727" (air 27 °C) has 25.8 / 25.3 / 25.2 / 24.8 psi; the car reports every pressure 0.1 psi lower. Expected shift: 2.5 °C warmer → −0.25 psi, so −0.1 psi on all four fits: 2727 is recognised, even though another setup with the same fuel, TC and ABS exists.

## AC

AC reports no electronics in clicks and no pit menu. SetupMan uses:

1. **The setup file AC opened last** since the game started (Windows' last-opened time; files opened within 2 s of the newest count as opened together). This needs the Windows setting described in [Setup recognition](Setup-recognition).
2. Among those, or among all setups when no file was opened: the **start fuel**, within 1.5 L.

If the values point to another setup than the opened file, the file wins (you can change values in the game after loading); the log says so.

SetupMan's own reads of the setups folder never change the last-opened time, so they can't confuse this.
