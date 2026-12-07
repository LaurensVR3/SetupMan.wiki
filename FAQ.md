# FAQ

**Is SetupMan free?**
Yes, and open source (MIT licence).

**Does it need an account or internet?**
No. Everything stays on your PC. It goes online only for a few optional things (brand logos, LFM, 3D maps): see [Backups and your data](Backups-and-your-data#privacy).

**Will it mess up my setups folder?**
No. It only reads the folder until you enable folder management, and then it backs the folder up first. See [Safety and performance](Safety-and-performance).

**Does it slow down my sim?**
It is built not to: idle CPU around 0.05% of one core, scanning paused while you drive. See [Safety and performance](Safety-and-performance#performance).

**Can I use it on a second PC or tablet?**
Yes, with network access and a PIN. See [Other devices and network](Other-devices-and-network).

**Does it change my pit menu or setups during a race?**
No. Pit stop advice is shown for you to enter; folder changes wait until you stop driving.

**Which ACC versions are supported?**
It is tested with ACC 1.10.4 (Steam). Setups from older versions are read too; the game version is read from the name or estimated from the file date.

**Can I use other people's setups?**
Yes: drop their setup files or ZIPs on a track page, or import their SetupMan data pack. Data pack laps are marked External and never count as your own.

**Why does SetupMan say a setup is "probably from" another?**
For setups you had before SetupMan, it guesses the family tree from file dates and how alike setups are. Correct it on the History tab. See [Versions and families](Versions-and-families).

**Why are my AC laps all "valid"?**
AC doesn't report whether a lap was valid.

**Where does AC Rally's telemetry come from?**
The game writes none and documents nothing, so SetupMan records the fields the community found it fills (stage clock, distance, position, car physics). See [Rally stages](Rally-stages).

**Why can't I change the values of an iRacing, RaceRoom or AMS2 setup?**
These games encrypt their setup files. SetupMan keeps every file and version and records your laps with it, but doesn't break the encryption. iRacing's values are shown once iRacing has shown them: click **Export** in the garage after saving. See [iRacing, RaceRoom and AMS2](iRacing-RaceRoom-and-AMS2).

**Why are my AMS2 setups under "Car not known yet"?**
AMS2's file names say neither car nor track. SetupMan learns them from the setups AMS2 saves or opens during a session. Set **Options → System → Shared Memory** to **Project CARS 2**, then load or save the setup in a session.

**Why doesn't SetupMan recognise my setup in AC EVO?**
AC EVO does not show which setup you opened. SetupMan goes by the values, so setups with the same fuel, TC and ABS look alike. Use **Manual setup select** under the top bar.

**Why is a number in my setup orange?**
It is outside the limits SetupMan knows for that car. Point at it to see them. In ACC and AC Rally this is only a mark: the game has the last word. See [limits](Setup-pages-and-values#limits).

**What personal details are in the log I attach to a report?**
Your setup names, the folders of your games, and a 3D location you entered. Your Windows user name, computer name, addresses on your network and network folders are left out.

**Where can I see what's planned?**
The [roadmap](https://github.com/LaurensVR3/SetupMan/blob/main/docs/ROADMAP.md).

**How can I help?**
Test a game and send a short report: [Help test SetupMan](Help-test-SetupMan).
