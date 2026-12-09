# Video telemetry

New in 1.1. SetupMan starts and stops recording in **OBS Studio** and remembers where every lap is in the video. In the [lap analysis](Lap-analysis), choose **Video** on the Track card, next to 2D and [3D](3D-track-view): each lap plays with its telemetry on the picture, in step with the graphs.

![Two laps as a split overlay in Lap analysis, with the graphs below](images/lap-video.jpg)

Video telemetry is off until you enable it in **Settings → Telemetry → Video**. Streaming is not affected: OBS records and streams separately.

![Settings → Telemetry → Video](images/settings-video.jpg)

Tested on the developer's sim rig with ACC and AC Rally (OBS 31, NVIDIA, a 5120 × 1440 screen). Other games, graphics cards and screens have not been tried yet: a [test report](https://github.com/LaurensVR3/SetupMan/issues/new?template=3-test-report.yml) helps a lot.

## Setting it up

1. In OBS (30.2 or newer): **Tools → WebSocket Server Settings**, enable the server and note the password (**Show Connect Info**).
2. In SetupMan: **Settings → Telemetry → Video**, enable it, enter the address (empty for OBS on this PC) and password, and press **Test connection**.
3. Choose **When to record**:
   - **Automatic**: from leaving the pits until 10 seconds in the pit box (30 seconds in the pit lane, so a drive-through keeps recording) or in the menus, or until the session ends. Races are recorded through the pit stops. A rally stage is recorded from the start line until 10 seconds after the finish; a pause during the stage does not stop it.
   - **Manual**: only when you start it.

Start and stop at any time with the **Record video** button at the top of every page (also on a phone or tablet), a **keyboard shortcut** that works while the game has the focus, or a **button on your wheel or button box** (**Choose button**, then press it). In Automatic mode, a recording you stop yourself stays stopped until you have been back in the pits.

## Picture and sound

- **What OBS shows**: your scene as you stream it, webcam and overlays included.
- **Game only**: without webcam, chat or overlays, in every game. Press **Set up game-only recording** once. After you confirm, SetupMan adds its own scene "SetupMan game only" with its own game capture "SetupMan game" and sound capture "SetupMan game sound"; your scenes and sources stay as they are. Before each recording SetupMan points those captures at the game that runs.
  - With the free **[Source Record](https://obsproject.com/forum/resources/source-record.1285/)** plugin the game is recorded by itself, also while you stream. Its sound is OBS's audio track 1: the same sound you stream (with your microphone if it is on track 1; **Edit → Advanced Audio Properties** in OBS sets which sources go to which track).
  - Without the plugin, SetupMan shows its scene while it records, never while you stream.
  - A picture wider than 4096 pixels (super-wide, triple screen) is recorded with HEVC at full size when your graphics card has it.
  - If Source Record writes no video file, SetupMan records the game-only scene instead and says why in Settings.
- Run the game in a window or borderless window (not exclusive full screen) so OBS can capture it.
- **Playing on a phone, tablet or another PC**: record in H.264 with OBS's colour format NV12 (OBS: Settings → Advanced → Video) at 40 to 80 Mbit/s. Settings tells you when OBS's settings are likely to cause trouble.

## Watching laps

The controls are in a column left of the videos:

![Two AC Rally runs side by side, each with its speed, gear and pedals on the picture](images/lap-video-side.jpg)

- **Layout**: **Side by side** (up to four laps), **Overlay** (the second lap see-through on top of the first, or **Split**: the left part of one video next to the right part of the other; the slider moves the line) or **One lap**.
- **Keep the videos at**: **Same position** keeps every video at the same point of the track, so you see where a lap gains (the other videos play a little faster or slower to stay level); **Same lap time** plays every video at real speed and lets the gap grow as on track.
- **Sound**: whose sound you hear, one lap at a time, or **Off**.
- **Telemetry on the picture**: lap time, gap, speed, gear, pedals and steering, each can be switched off.
- **Playback**: Space plays, the arrow keys step one frame, 0.25× and 0.5× slow it down, 2× and 4× speed it up.
- **The graphs below**: paused, the video follows the cursor in the graphs and the track map. **Click** a graph to jump there (playing, it goes on playing from there), **drag** a graph to move along the lap, **Shift + drag** to zoom in.
- **Optimal lap**: with **Only laps with video**, the [optimal lap](Optimal-lap) plays piece by piece, each from its own lap's recording.
- **Size**: Normal keeps the graphs in view, Large uses the whole window height, Full screen the whole screen (Esc to leave).

## Sync

Each video is placed in time by itself, usually within a frame or two.

**Auto sync** puts every recording exactly in step, using the game's own lap timer on the picture:

1. Press **Mark the lap timer** and drag a box around the running lap (or stage) time, as tight around the digits as you can.
2. Say where it is: **On the HUD** (the game's own display, in the same place for every car: the box is used for every car of the game that has none of its own) or **On this car's dashboard** (this car only; every car's dashboard is different). In AC Rally only some cars show the stage time on the dashboard: switch the HUD on in the game for the others.
3. From then on every new recording is synced by itself the first time you watch it: SetupMan reads the seconds around each lap's start and end in a small video you don't see, finds the moment the timer jumps back to zero (or the stage clock starts), and stores the correction.

**Sync again** reads the timer again; **Mark the lap timer again** after you changed the HUD or the camera. If the timer is not found clearly, SetupMan says so and changes nothing.

By hand: **Adjust sync** on the lap card. Pause where the game's lap timer is easy to read and compare it with SetupMan's lap time on the picture; type the difference in ms or use **−50** and **+50**. **Video delay** in Settings corrects every recording.

## Disk space and kept laps

Recordings stay until SetupMan's videos use more than the **disk limit** (100 GB unless you change it). Then the oldest recordings are deleted, except the laps you keep:

- the fastest lap of every session,
- the fastest lap on video per car and track,
- complete races,
- the last laps (you choose how many),
- every lap you starred with **☆ Keep video** on its lap card.

Kept laps are first cut out into short clips, without losing quality. Only recordings SetupMan made are ever deleted; recordings you start in OBS yourself are never touched. A recording that Automatic mode started and that ends without a single lap (out of the pits and straight back in, a results screen that keeps the car running) goes to the Recycle Bin at once. Videos are in **Videos\SetupMan** unless you choose another folder.

## Data packs

Tick **Include videos** when you create a [data pack](Data-packs-and-sharing) to send the chosen laps' videos along (a lap at 1080p is roughly 100 to 400 MB). The receiver watches them in the lap analysis; they are removed with the pack.
