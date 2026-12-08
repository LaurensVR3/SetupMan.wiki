# Brakes and the extra log

## The extra telemetry log

The games' MoTeC files have no car position, fuel, lap validity or brake wear. While you drive, SetupMan records those and more in its **extra log**:

- car position (for an exact track map and the 3D view),
- fuel, lap validity, pit lane,
- slip angle and slip ratio, wheel slip,
- brake pressure, brake temperature, pad and disc wear,
- ride height, pitch, roll, heading,
- TC and ABS at work, TC/ABS level, engine map, brake bias,
- air and track temperature, track grip, rain.

About **10 readings per second**, a few MB per hour, stored in SetupMan's own folder and **included in full backups**. Only while a session is live (not in menus, pause or replay).

With it, the track map follows the car's real position, [brakes over a session](#brakes-over-a-session) shows the wear, the pit stop's standing time is measured, and the extra channels appear under **Channels** in the lap analysis, marked "extra".

Enable or disable it in **Settings → Telemetry → Games** (on by default). What each game can give differs: [Supported games](Supported-games).

## Brakes over a session

Open a session on a Telemetry track page and select **Show brake wear and temperatures**. Made for long stints.

![Brakes over a session: pad life, brake temperature, wear per lap and per hour](images/telemetry-stint.jpg)

- **Pad life at the end of each lap**, per wheel, with pit stops marked.
- **Brake temperature, lap average**, per wheel.
- A table with pad life from start to end, **pad and disc used per lap and per hour**, average and highest brake temperature.

Per lap leaves out laps through the pit lane; per hour counts all driving. Pad and disc life are shown as ACC reports them. Without an extra log, brake temperatures come from ACC's own files for the laps they kept.
