# Versions and families

## Versions

Every time a setup changes, in the game or in SetupMan, SetupMan keeps a new **version**. Nothing is ever overwritten.

The **History** tab of a setup lists the versions, newest first, each with a short summary such as "Brake bias +2, Rear wing −1". **Show changes** lists the full difference from the previous version, or compares any two versions. When laps were recorded with both versions, the comparison starts with their lap times, so you see what a change was worth.

![The History tab of a setup](images/setup-history.jpg)

A new version is only made when a value that counts changes. Saving the same setup again, or changing only the tyre set, telemetry laps or ACC's fuel estimate, doesn't make a new version (the latest file is still stored).

## Families

SetupMan also works out which setup was made from which: a **family**. The track page's **Families** tab shows every family as a tree.

![The Families tab: setup trees with how alike each setup is to its parent](images/track-families.jpg)

- A **solid line** is a link SetupMan saw happen (you saved a setup under a new name while SetupMan was running).
- A **dashed line** is SetupMan's guess for setups you had before SetupMan: from file dates and how alike the setups are ("probably from v1, 89% alike").
- Faded entries are setups that are no longer in the game folder.

Correct a wrong guess on the setup's History tab.

**Branch or continuation?** A new file made from a setup that still exists is a **branch** in the same tree. If the old file is gone (you renamed it), the new file **continues the same line** as a new version.

How the guess works: [Calculations: versions and families](Calc-Versions-and-families).
