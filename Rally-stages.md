# Rally stages

In **AC Rally**, a **stage counts as a lap**: from the moment you cross the start line until the finish line. SetupMan records the time, the telemetry and the car's position, without a setting to switch on.

A stage you restart or leave is not kept.

## Your stages

**Telemetry** → **AC Rally** shows every stage you drove, with its outline, time and cars. Stages of the same name are compared with each other; choose the setup on the session page, because AC Rally does not say which one is loaded.

![A stage of AC Rally with its outline and times](images/rally-stage.jpg)

## Comparing two runs

Select two runs and **Compare laps**. They are compared by the **position along the stage**, not by the distance driven, so corners still line up after a spin, driving back, or a reset to the track. The result shows where the second run gained or lost time.

![Two runs of a stage compared, with the resets marked on the map and the graphs](images/rally-analysis.jpg)

## Resets to the track

A **round arrow** marks each reset, on the map, in 3D and on the graphs. The lap card lists them, with the time until the car passed that point again: that is what the reset cost you. Click one to zoom in.

## 3D on real roads

Open the stage in [3D](3D-track-view). SetupMan looks the stage up by its name on OpenStreetMap and lays your run on the roads there. It counts only when nearly all of the run lies on roads and no other place fits, so a wrong place is never shown.

![A stage in 3D on the real terrain](images/rally-3d.jpg)

Not found? **Location…** accepts coordinates or a village a few kilometres away. Stages in places that don't exist can't be placed.

## Setups

AC Rally keeps **all setups in one save file**. SetupMan shows every setup of every car, keeps their history and compares them.

- **Change values**: numbers such as springs, anti-roll bars, pressures, camber, toe and preload. Parts chosen from a list, such as gears and brakes, are changed in the game.
- **Limits** of 20 cars are known; a value outside is marked in orange and never refused (see [limits](Setup-pages-and-values#limits)).
- **Write to AC Rally** puts the change in the save file: only with the game closed, after a backup, and only that setup. A backup puts it back: Settings → Backups & bin.
- New setups, and renaming and removing them, are done in the game.

## What the game doesn't give

AC Rally has no official documentation of its live data. SetupMan reads the fields the community found the game fills. There is **no fuel use and no tyre wear**, so those graphs are missing, and there are no pit stops, so there is no fuel plan or pit stop advice.

## Related

- [Telemetry overview](Telemetry-overview), [Lap analysis](Lap-analysis), [3D track view](3D-track-view)
- [AC and AC Rally telemetry recording](AC-telemetry-recording)
