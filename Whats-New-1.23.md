# What's New in 1.23

> [!NOTE]
> **Solved in 1.24**, see [What's New in 1.24 to 1.30](Whats-New-1.30). The warning below is kept as a record of 1.23.
>
> **Bullet is currently not functional.** On 2026-12-16 Riot Vanguard closed a match that used the on-disk
> provider with "your game files are corrupted, Riot Vanguard integrity violation". Do not use Bullet until a fix
> is released. If you saw this error, run **Repair** for League of Legends in the Riot Client.

## New

- **Full loading.** A control panel option, off by default, for games installed on a hard disk. When it is turned
  on, and each time Bullet starts with it on, Bullet reads the most useful game files (active map, Common, Global,
  UI, the recent champions) into the Windows file cache, so the next match loads them from memory. A window shows
  the progress, the time left and a warning not to open League of Legends; when it ends it says League can be
  opened. It does not run on an SSD, stops as soon as League opens and never uses more than half of the memory.
  Light loading stays off while full loading is on.
- **Faster first arm of a new skin.** The patch is planned in the background as soon as a skin is chosen, so the
  arm finds the work done: planning a never-used skin went from about 2 s to about 0.1 s.
- **Diagnosable logs.** The default log now explains a failed or slow match on its own: machine profile, startup
  phases, each arming step with its timings, the provider chosen and why the others were refused, skin generation,
  and the client and party connections. Repeated lines became counts, and player names, Riot IDs, PUUIDs and match
  ids stay out of the log and of the exported diagnostics.

## Fixed

- **Turning full loading on** starts it right away, with its window, instead of only saving the option.
- **In-client UI.** A client page reload no longer throws a script error; TFT pages and the Explore tab load again.
- **Updates.** The in-app update no longer waits for the setup to close Bullet, and the setup reopens Bullet even
  when the install fails. Accepting an update during a match shows a notice that it installs when the match ends.

See [On-Disk Injection](On-Disk-Injection) and [Overlay Pipeline and Mod Compat](Overlay-Pipeline-and-Mod-Compat).
