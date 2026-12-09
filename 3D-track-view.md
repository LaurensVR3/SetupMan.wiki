# 3D track view

Select **3D** on the Track card of the [lap analysis](Lap-analysis). Every lap is drawn on its own driving line on the real, hilly track, with a wall standing on it.

![Two laps at Laguna Seca in 3D on satellite photos, with speed as the wall height](images/analysis-3d.jpg)

## Controls

- **Height**: the channel for the wall's height (for example speed).
- **Colour**: the lap's own colour by default; choose **Throttle / brake** (green on the throttle, red on the brakes, grey while coasting) or any other channel.
- The wall's size follows the zoom by itself, so it stays readable close up and far away.
- The **i** button explains how to move around: drag to rotate, right-drag to move, wheel to zoom. The camera stays where you put it.
- Point at the graphs and a marker per lap shows exactly where the car was; click a line to move the cursor there.
- The 3D view stays at the top while you scroll through the graphs below it.
- An [optimal lap](Optimal-lap) is drawn on the line of each of its pieces, with its joins as dots.

## Position

- **Exact position**: laps driven with SetupMan's extra telemetry log use the car position the game reported.
- **Approximate position**: older laps are drawn on the track's typical line. Their channel values are still their own.

## Photos and terrain

![Settings → Telemetry → 3D track view: the MapTiler key and the offline aerial photos](images/settings-telemetry.jpg)

- **Satellite**: sharp photos at every track with your own free **MapTiler** key (Settings → Telemetry → 3D track view). They load from MapTiler while you are online and are not stored.
- **Aerial photo**: where a government offers aerial photos under an open licence (Zandvoort, Zolder, Spa, Nürburgring, Red Bull Ring, Paul Ricard, Barcelona, Valencia, Suzuka, the US tracks), **Download aerial photo** keeps them on this PC for offline use (a few MB to about 25 MB per track). Delete them in Settings → Telemetry → 3D track view.
- The **terrain** is downloaded the first time you open a track in 3D and kept. The first time also places the game's track on the real map, which takes a few seconds.

## Which tracks

- **24 circuits** are included, and need no search.
- **Other circuits and modded AC tracks** are looked up on OpenStreetMap, by their coordinates or name, the first time you open them in 3D. The place counts only when your lap really lies on a race track there.
- **Street circuits and rally stages** are placed on ordinary roads, from a lap or stage with the car position. A stage is first tried where the other stages of the same rally lie (AC Rally builds a rally on one map), then by its name. The roads come from OpenFreeMap (OpenStreetMap data), once per track. Mount Panorama ships with SetupMan as its road sections. See [Rally stages](Rally-stages).
- **Location…** shows how a track was found and lets you enter coordinates or a name. Fictional tracks can't be placed.

For a track that doesn't exist in real life, the Track card's map is the only view. Nothing is sent to a map service before you open 3D.
