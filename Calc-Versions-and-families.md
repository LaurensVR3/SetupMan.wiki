# Calculation: versions and families

Used on: History tab, Families tab, Recent changes.

## When is something a new version?

A new version is stored only when a **counted** value changes (see [similarity](Calc-Similarity-and-duplicates) for what counts). Changing only the tyre set, telemetry laps or ACC's fuel estimate does not make a new version, but the latest file content is always kept.

## Links SetupMan sees happen

While SetupMan runs, it watches the setups folder (Windows tells it about changes; it doesn't poll).

- **Saved under a new name, the old file still there**: a **branch**, a new setup in the same family.
- **Saved under a new name, the old file gone** (renamed or deleted): the same line **continues** as a new version.
- **Auto-rename**: when the game saves again under a setup's old name, the save becomes a new version of the renamed setup.

These links are drawn as **solid lines**.

## The probable history (setups from before SetupMan)

For setups you already had, SetupMan rebuilds a **probable** history from file dates and similarity:

1. Setups are sorted by the date they were last saved.
2. Each setup is linked to the most alike **older** setup of the same car and track, if they are at least **80%** alike (the history threshold, Settings → Comparing & history).
3. When the names match apart from session, temperature, version or lap time parts (for example "ABC R 2027 1.10.3" and "ABC R 3040 1.10.4"), **65%** is enough (the name threshold).
4. Below that, a setup starts its own family.

These links are drawn as **dashed lines** with the percentage ("probably from v1, 89% alike"). Correct them on a setup's History tab; your correction is kept.

## Game version estimate

When a name has no game version, SetupMan uses the ACC version that was current on the file's last saved date (from ACC's patch release dates). It is shown in *italics* as an estimate.
