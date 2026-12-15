# LCU Integration and UI Modes (`bullet-lcu` & `bullet-platform`)

Bullet integrates with the League Client Update (LCU) using standard client APIs without Pengu Loader
and without modifying Riot's client binaries.

## Universal LCU & Standalone TFT Discovery

Bullet connects across all Riot International regions, Tencent/WeGame installs, and standalone TFT:
1. **Lockfile Discovery (`Lockfile::find_lockfile_path`):** Searches explicit overrides (`LCU_LOCKFILE`),
   running client process directories (`LeagueClient.exe`, `LeagueClientUx.exe`, `TFTClient.exe`,
   `TFTClientUx.exe`), WeGame's `LeagueClient/lockfile` layout, and Riot Client metadata (`league_of_legends.*`
   and `tft.*` / `teamfight_tactics.*` patchlines).
2. **Command-Line Credential Fallback (`Lockfile::parse_ux_cmdline`):** Reads `--app-port` and
   `--remoting-auth-token` via `NtQueryInformationProcess(60)` on Windows (no `PROCESS_VM_READ`) or
   `/bin/ps` on macOS.
3. **Tencent/WeGame Compatibility:** Automatically recognizes `wegame`/`rail_apps`/`TCLS`/`Global.zh_CN.wad.client`
   and `LeagueClient/Config/LeagueClientSettings.yaml`, keeping the Control Panel status green when
   the Tencent client runs elevated by default.
4. **Reconnect Skin Switching:** Dropping to `GamePhase::Reconnect` resets the failed-arm, pending-arm
   and LCU-divergence guards, displays the Slint selector, waits up to 3 s if the game process is
   still exiting, and re-arms the newly chosen skin after a 50 ms debounce before reconnecting.

## Two Selection Modes (`IN_CLIENT_UI`)

1. **Native In-Client Mode (`bullet_ltk` via CDP):**
   - Synchronizes champion skins, chromas, custom mods, Identity cosmetics, Party status, and the
     **TFT Cosmetics** tab (Tacticians, Booms, Portals, Arenas) directly inside the client without
     Pengu Loader or external managers.
   - Uses adaptive CDP pacing (5 s backoff after a CDP error, 1.5 s idle drain, no dock reflow when
     nothing changed) and suppresses desktop chroma bulk-fetching while the Slint overlay is hidden
     and during `Reconnect`, to prevent client stutter.
   - Identity catalogs (summoner icons, titles, skins; about 11 MB of JSON) load only when an
     identity or backdrop is active, never at client launch.
   - Automatically falls back to the Slint desktop window during `Reconnect` or if CDP is unavailable.

2. **Bullet Desktop Window (Slint):**
   - Borderless floating overlay positioned dynamically next to the League Client window.
   - 4-tab Control Panel (`Home | Skins | Party | Support`) with WCAG 2.1 AA contrast, StarGate
     one-click "Copy code", and zero unnecessary startup popups when `OnDisk` is ready.

## Synchronized Localization (`bullet_platform::i18n`)

Bullet ships complete translations for **English (`en`)**, **Português BR (`pt`)**, **Español (`es`)**,
**简体中文 (`zh`)**, and **繁體中文 (`tw`)**. Changing the language in the desktop Control Panel
immediately propagates `active_language().code()` to the in-client UI and re-renders active views.