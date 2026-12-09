# Lap analysis

Tick up to **four laps** anywhere (Best laps, Setups, Sessions) and select **Compare laps**.

![Lap analysis of two laps: result, track map, car, graphs and turns](images/analysis-full.jpg)

The laps are put on top of each other **along the distance** from the line, each stretched to the length of the first lap so corners line up (rally stages: along the position on the stage). The first lap is blue; the others are orange, teal and pink.

Laps are named "Lap n" within one session, by their setup when you compare setups, otherwise by their day; by their car when the cars differ. Each lap's card has **Make reference**, **Remove** and, for the others, **Compare against this** (makes it the first lap).

## Result

![The result row](images/analysis-results.jpg)

The difference over the lap, where the second lap lost and gained the most (click to zoom in), top speed, full throttle and time on the brakes of every lap.

## Graphs

![Time difference and the Driver graphs](images/analysis-charts.jpg)

- **Time difference** to the first lap: shaded red where the second lap loses time, green where it gains.
- **Driver, Tyres, Brakes, Suspension**: ready-made sets of graphs. **Channels** picks any channel the file has. **Add preset** keeps your own set of graphs, by name; the same on every device.
- Point at a graph to read every lap at that point.
- **Drag** a graph to move along the lap, **Shift + drag** to zoom in on the dragged part, double-click for the whole lap, **Ctrl + wheel** zooms, **Shift + wheel** moves along the lap.
- **Click** a graph to put the cursor there; with [video](Video-telemetry) the lap video jumps there too (and goes on playing if it was).
- Keyboard: arrow keys move the cursor, **+** and **−** zoom, **0** shows the whole lap.

![The Brakes set](images/analysis-brakes.jpg)

## Optimal lap

**Add optimal lap** on a lap's card adds the fastest lap you could really have driven in that session: your laps pieced together only where the car was in the same state. Its joins are dots in the graphs and on the map. See [Optimal lap](Optimal-lap).

## Track map

The Track card shows the circuit in **2D**, in [3D](3D-track-view) on the real terrain, or as [video](Video-telemetry) when the laps were recorded with OBS.

In rally stages, a round arrow marks every reset to the track: see [Rally stages](Rally-stages).

The circuit with the official turn numbers: green where the second lap gains time, red where it loses. Click the map to move the cursor there. The map follows the car's real position when the [extra log](Brakes-and-the-extra-log) was recorded ("Map from car position"); otherwise it is calculated from speed and yaw rate. Choose **3D** for the [3D track view](3D-track-view).

## Car

Tyre pressure, tyre temperature and brake temperature per wheel, coloured from cool to hot: the lap average, or the value at the cursor once you point at a graph.

## Turns

![Time gained or lost in every turn, and why](images/analysis-turns.jpg)

The time gained or lost in every turn with a bar, and **why**, for example "Braking 12 m later · Minimum speed +4 km/h · Exit speed +3 km/h". Only reasons that explain the gain or loss are shown. Click a turn to zoom in.

## Turn numbers

Turns use the circuit's **official numbers**, taken from Wikimedia Commons track maps, so T5 is the T5 you know. Point at a turn number for its name, where known. For a track without official numbers yet, SetupMan counts the slow points itself and the Turns card says so.

## Dark mode

![Lap analysis in dark mode](images/analysis-dark.jpg)

How the alignment, time difference and turn reasons are worked out: [Calculations: telemetry](Calc-Telemetry).
