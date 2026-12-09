# Optimal lap

The **optimal lap** is the fastest lap you could really have driven: SetupMan pieces it together from your own laps of one session, driven with one setup version, and joins two laps only where the car was in the same state on both.

![Lap analysis of the optimal lap of a 47-lap race at Paul Ricard against the fastest real lap: the dots are the joins](images/optimal-lap-analysis.jpg)

## Why not the best sectors added up

Data loggers show the **best sectors added up** (also called the theoretical best lap). That lap can't be driven: an early apex on one lap and a late apex on the next leave a corner at a different speed, a different place on the track and pointing a different way, so the two halves don't fit together. The optimal lap only joins laps where they fit. It usually comes out a few tenths faster than your best real lap and slower than the best sectors added up. With many laps it can beat that sum too, because it may change laps in the middle of a sector.

## Opening it

- **Lap analysis**: **Add optimal lap** on a lap's card adds the optimal lap of that lap's session.
- **Track page**, tab **Sessions**: **Optimal lap** on a session opens it against the session's fastest lap.

![A session on the track page with the Optimal lap button](images/optimal-lap-session.jpg)

A recording with practice, qualifying and race is shown as one entry per session, and each has its own optimal lap: track conditions can change a lot between them. Open it from the session you want; the fastest lap of the evening may be in qualifying, with only a few laps to choose from.

Laps used: valid full laps with telemetry, no pit laps, the same setup version, no laps from [data packs](Data-packs-and-sharing). At least two are needed.

## The card

![The optimal lap's card](images/optimal-lap-card.jpg)

- The **time**, how many **joins**, how many laps it uses pieces of, and how many laps were looked at.
- Your **best real lap** and the **best sectors added up** (not drivable) to compare.
- **Use all sessions**: every session driven with this setup version, on any day. More laps to choose from, but the track conditions may differ.
- **☆ Make reference**: makes it the [reference lap](Telemetry-overview#reference-laps) for that car on that track. **Fastest vs reference** on the track page then compares against it. Made the reference with **Use all sessions**, it grows with every new session driven with that setup version.

## Graphs, 2D and 3D

The optimal lap works everywhere a lap does: the time difference, every graph, the 2D map, the turn table and the [3D track view](3D-track-view). The **dots** mark the joins: a filled dot where the car position confirmed the join, an open dot where it was matched without it. Point at a dot on the map to see which laps meet there.

![The optimal lap in 3D at Paul Ricard, with its joins as dots](images/optimal-lap-3d.jpg)

## Video

When at least two of its laps were recorded with [video telemetry](Video-telemetry), the card offers **Only laps with video**. The optimal lap is then pieced together only from laps you can watch, so it may be a little slower. In the Video view every piece plays from its own lap's recording, each with its own sync, and at every join the picture changes to the next lap's video without waiting. **All laps** goes back. An optimal lap made only of laps with video can't be made the reference.

## Good to know

- **Race laps** can include a tow from a car ahead; fuel load is not corrected for.
- **Older ACC laps without a car position** (from before SetupMan's [extra log](Brakes-and-the-extra-log)) are used too, but their joins are less accurate (open dots); see below.
- Rally stages have no optimal lap.
- The first calculation for a session takes a few seconds; it is done only when a page asks for it, never while you drive.

## How it is calculated

The rule comes from research on self-learning racing controllers (Rosolia and Borrelli, *Learning Model Predictive Control*): a lap may only switch to another lap at a state that lap really had, because what that lap did from there is known to be drivable.

1. **One track coordinate.** Every lap is put on metres along the track of the fastest lap that has car positions. With the extra log, the car position decides where a lap is (corrected slowly, over about two seconds, so reading noise doesn't count).
2. **Join points every 5 m.** Two laps may be joined at a point only when all of these hold:
   - a **calm stretch**: less than 0.4 G of cornering;
   - **speed** within 1.5 km/h, the same **gear**, **throttle** within 15 % and **brake** within 10 % of pedal travel;
   - where both laps have a car position: the same place **across the track** (within 0.6 m), **heading** the same way (within 1.5°).
3. **The fastest legal route.** SetupMan finds the fastest combination exactly (a shortest route over the join points). Every piece is at least **100 m** long and every join costs **0.01 s**: without that, a long session gave 200 joins that harvested reading noise and beat even the best sectors added up.
4. **The lap is a loop.** The lap that finishes the optimal lap must cross the line the way the lap it starts with did. Otherwise the start would profit from a better last turn than the one driven.
5. **Laps without a car position** are lined up by how sharply the car turns per metre (yaw rate ÷ speed), turn by turn, and only where the match is clearly the best. They may be joined only within 30 m of such a place, and every join is charged the time to drive 4 m, because it can be a few metres off. Tested on laps whose positions were hidden on purpose, the result came out 0.15 to 0.2 s slower than with positions, never faster.
