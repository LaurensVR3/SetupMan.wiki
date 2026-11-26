# Calculation: temperature adjustment

Used on: More → Adjust for another temperature.

SetupMan learns from **your own setups**; it doesn't use a physics model.

## Steps

1. **Find your setups with a temperature**: setups of the same car and track with a temperature in their name (read with the per-author rules from Settings → General).
2. **Find pairs that are variants of each other**: at least **70%** alike, or the same name apart from the temperature, session, version and lap time parts.
3. **Change per °C**: for each pair and each setting, the change divided by the difference in track temperature. Settings used: the **four tyre pressures** and the **two brake ducts**.
4. **Median**: per setting, the median of the changes per °C over all pairs (one odd pair can't swing it).
5. **Propose**: current value + median change per °C × (target track temperature − the setup's track temperature), rounded to the game's steps.
6. The first pit strategy's tyre pressures follow the main ones.

The dialog shows what each change is based on. Nothing is saved until you choose to; the result is a new setup with the new temperature in its name.

## When it can't propose

- The setup's name has no temperature: it asks for one.
- No usable pairs: it explains why (for example, all your setups of this car were made at the same temperature).

## Example

Your setups "ABC R 2030" (track 30 °C) and "ABC R 2238" (track 38 °C) differ by −0.4 psi on all four tyres and +1 on the front brake duct: −0.05 psi and +0.125 duct per °C. Adjusting a 30 °C setup to 34 °C proposes −0.2 psi on all tyres and +0.5 → 1 click on the front duct (rounded to the game's steps).
