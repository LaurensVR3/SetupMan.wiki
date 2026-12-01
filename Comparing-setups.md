# Comparing setups

## Compare tab

On a track page, select two or more setups and open the **Compare** tab. Settings that differ are highlighted, with the change in the last column.

![Two setups compared: only the six settings that differ](images/track-compare.jpg)

- **Only show differences** hides the settings that are the same.
- **Also show ignored settings** shows settings left out of the comparison (see below).
- The header says how alike the setups are ("93% the same, 17 clicks apart in total").
- When laps were recorded with the setups, the comparison starts with their best and average lap and the track temperature they were driven at; the fastest is marked.

Setups hidden from the game can be compared too (their newest version). On a setup's History tab you compare two versions the same way.

## Similarity map

The **Similarity map** tab shows how alike every pair of setups is, as a percentage of settings that are the same. Darker means more alike; a thick border marks duplicates (at least 95% the same). Click a square to compare those two.

![The similarity map of the setups of one car on one track](images/track-similarity.jpg)

## Ignored settings

Some settings say nothing about how a car is set up, so they are left out when SetupMan decides how alike setups are. They are still shown, in grey:

- the car name and the file name
- the tyre set (just the set selected when saving)
- telemetry laps
- ACC's fuel-per-lap estimate (often wrong)
- values ACC works out itself (static camber, linear toe, rod length) and the track's BoP type

## Settings

**Settings → Comparing & history** sets the percentages used for near-duplicates and for the family guess.

![Settings → Comparing & history](images/settings-compare.jpg)

How the percentage is worked out: [Calculations: similarity and duplicates](Calc-Similarity-and-duplicates).
