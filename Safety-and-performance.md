# Safety and performance

## What SetupMan never does

- **It never changes your setups folder** unless you enabled [folder management](Folder-management) for that game, and then only after a full backup of the folder.
- **It never changes anything while you drive.** Folder changes wait until you stop.
- **It never deletes a setup outright.** Removed setups go to the bin for 30 days; hidden setups stay stored forever.
- **It never changes the games' telemetry files.** Only **Delete…** moves the files of one session to the Windows Recycle Bin, after you confirm them by name; **Restore telemetry…** puts back what is missing and never replaces a file.
- **It changes AC Rally's save file only when you select Write to AC Rally**, with the game closed, after a backup, and only that one setup.
- **It never writes AMS2's setups folder**, also not with folder management: AMS2 names its files itself and would no longer find them.
- **It never answers a web page of another site**, reading included: a page you visit can't make SetupMan do anything.
- **It never changes the game's settings or pit menu.** Pit stop advice is for you to enter.
- **It never sends commands to the game.** ACC's broadcasting connection is only read.
- **It never changes Windows settings**, apart from the Start with Windows entry when you enable it. It explains the last-opened setting for AC recognition, but leaves switching it to you.
- **It leaves no trace in your setups folder**: its reads don't even change a file's last-opened time.

## Performance

SetupMan is built to run next to a sim without being noticed:

- **Idle**: well under 1% of one CPU core (measured around 0.05%). Nothing polls heavily.
- **Folder changes** come from Windows notifications, not from scanning again and again.
- **While driving**: scanning pauses. The live data is read once per second for lap recording, 10 times per second for the extra log, and 50 times per second for the telemetry SetupMan records (AC, AC Rally, LMU, iRacing, RaceRoom, AMS2). Each reading is one small memory copy.
- **Telemetry indexing** waits until you stop driving. The first index of a large MoTeC folder (2,000 files, 43 GB) takes about 35 seconds in the background, once.
- **Memory**: about 30 MB after a scan of 1,000 setups.

Notice a frame rate drop with SetupMan running? Please report it: see [Help test SetupMan](Help-test-SetupMan).

## Open source

SetupMan is open source (MIT). Every release is built by GitHub from the public source and published with a SHA256 checksum. It is pure Go with a few libraries, and the pages load nothing from the internet.
