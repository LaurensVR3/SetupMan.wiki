# Calculation: similarity and duplicates

Used on: Compare tab, Similarity map, duplicate counts, Remove duplicates.

## Similarity score

1. Each setup is **flattened into fields**: every setting is one field, and every element of a list is its own field (four tyre pressures = 4 fields).
2. Included: every setting value and the pit strategies (fuel, number of stops, pads, each distinct pit strategy).
3. **Excluded** (still shown, in grey): file name, car name, tyre set, telemetry laps, ACC's fuel-per-lap estimate, the track's BoP type, and values ACC works out itself (static camber, linear toe, rod length).
4. **Similarity = the percentage of fields that are identical.**

Every field counts equally: a click of brake bias weighs as much as a click of rear wing.

Next to the percentage, SetupMan shows the **total click difference** ("93% the same, 17 clicks apart in total"): the sum of the differences of all fields, in the game's steps. Two setups can be 95% the same yet far apart if the few differences are large.

### Example

Two ACC setups with 86 counted settings, 6 of which differ (4 tyre pressures, 2 brake ducts): 80 ÷ 86 = **93%** the same.

## Duplicates

| Kind | Rule |
|---|---|
| **Identical** | 100%: every counted setting is the same |
| **Near-duplicate** | At least the near-duplicate threshold, **95%** by default (Settings → Comparing & history) |

Setups are only compared within the same car and track.

## Which duplicate to keep

Per set, Remove duplicates proposes:
1. a name without a copy mark ("(2)", "(1)", "- Copy", "copy 2"),
2. among those, the name that follows the naming standard best,
3. then the newest.

If every name has a copy mark, the newest. You can always pick another.
