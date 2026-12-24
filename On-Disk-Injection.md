# On-Disk Injection (`bullet-inject::wadalign`)

> [!NOTE]
> On 2026-12-16 a match armed by this provider was closed with "your game files are corrupted, Riot Vanguard integrity violation" (game exit code `0x1B6E`). Solved in 1.24. If you still see this error, run **Repair** for League of Legends in the Riot Client and open an issue.

Bullet's primary injection provider writes the chosen skin **into the game's own WAD archives**,
before the game process starts, and restores them afterwards. There is no in-game DLL hook and no
suspended process: the game simply reads files that already hold the skin.

> **What this means for your installation.** Files under `DATA/FINAL/` are modified while a match is
> armed and restored when it ends. If anything ever leaves them inconsistent — a crash at the wrong
> moment, or two skin tools armed at once — the Riot Client's own file verifier is the way back:
> **League of Legends -> Settings -> Repair**. It revalidates the installation and re-downloads only
> the blocks that differ.

## The constraint: the table of contents never changes

A WAD archive's table of contents records, for every entry, its offset, compressed size,
uncompressed size, and an `XXH3_64` checksum of the stored bytes. The game refuses an archive whose
table does not describe its contents.

Bullet never rewrites the table. Every replacement payload is built to occupy **exactly** the
original compressed size, and 32 bytes inside a skippable `zstd` frame (or raw padding block for
`.bnk` audio banks) are solved so that `xxh3_64(chunk)` equals the checksum the table already
records. On `x86_64` CPUs with AVX2, the `XXH3_64` solver, ASCII path hashing, and DXT5 texture
encoder dispatch to `core::arch::asm!` SIMD kernels at runtime with a portable Rust fallback.

## Two-stage BIN rewrite & `skin0.bin` stub

A player who does not own a skin is sent `SkinID(0)` by the server. Bullet replaces the champion's
`data/characters/<champion>/skins/skin0.bin` with a `PROP` v3 stub carrying dependency links to the
real skin's parts hosted in donor slots.

For heavy multi-form skins (such as Exalted/Ultimate skins with `Ctrl+5` cycles), `borrow::rewrite`
runs a **2-stage placement**:
1. **Stage 1:** leaf assets (`.skn`, `.skl`, `.anm`, `.tex`, `.bnk`, `.wpk`) and leaf `.bin` files
   are placed into own or donor slots.
2. **Stage 2:** parent `.bin` files (including `skin0.bin` and animation graphs) are rewritten so
   every `LINK`, `FILE`, and `STRING` reference points to the placed donor slots **before** the
   parent `.bin` is itself compressed and hosted.

## Dynamic donor pool & map-aware audio

Parts that do not fit their own slot are hosted across three verified donor pools:
- **Dynamic font donors (`ux/fonts`):** discovered per installed client locale across `UI.wad.client`
  and `Bootstrap.windows.wad.client` (up to 14.4 MB per slot) and cached in
  `%LOCALAPPDATA%\Bullet\cache\font_donors.json`. Slots over 1.5 MB are reserved for heavy payloads
  so 5-stack Party lobbies with multiple multi-form skins balance cleanly.
- **Map-aware audio bank donors (`.bnk` / `.wpk`):** champion banks (tier 1) and active-map banks
  (tier 2/3, separating `Map11` Summoner's Rift from `Map12` ARAM so Rift never borrows ARAM-only
  banks), plus `.wpk` matching strictly into `BankKind::Wpk` slots.
- **Curated `Global.wad.client` donors:** 44 proven-unloaded slots, automatically disabled for
  `ASSETS/UX/TFT/*` whenever the active queue is TFT (`map_id == 22`).

## Performance & HDD optimization

- **Persistent `BWS1` TOC cache + startup prewarm:** `host_index` persists slot metadata per game
  build in `%LOCALAPPDATA%\Bullet\cache\wad_slots\*.bin`, and `prewarm_static_caches` warms both
  `BWS1` and `font_donors.json` at startup in Windows background I/O mode (`THREAD_MODE_BACKGROUND_BEGIN`).
- **Cooperative cancellation (`CancelOnDrop`):** switching skins in the carousel cancels any
  in-flight `plan_patch` immediately so abandoned builds never compete for disk I/O.
- **Adaptive multi-thread `zstd` (`zstdmt` + LDM):** large payloads (> 4 MiB, such as the 20 MB
  `lol.stringtable`) jump directly to multi-thread LDM when the required compression ratio is >= 6x.
  LDM tries level 17 with a `2^25` window first (about 2.5x faster than level 19 and smaller), then
  falls back through `(19, 23)`, `(19, 25)` and `(22, 23)`, using up to 16 worker threads.
- **Persistent chunk cache:** solved large chunks are kept in an in-memory LRU (16 entries) and
  persisted to `%LOCALAPPDATA%\Bullet\cache\wad_chunks_v1`, so the first arm after a restart does
  not recompress them.
- **Raw rewritten BINs:** `.bin` files rewritten by the borrow stage are handed to placement
  uncompressed instead of being recompressed at `zstd` level 19, which saves about 780 ms per arm.
- **Arming debounce:** 250 ms before the first arm and 300 ms when the pick changes, and 50 ms in
  `Reconnect`, so a last-second lock or a reconnect swap is armed in time.
- **Client-friendly prefetch:** the OS page-cache warm-up of the champion's WADs runs only in Champ
  Select once a champion is chosen (never at client launch, in the lobby or in TFT), is capped at
  192 MiB, reads 512 KiB at a time with a 16 ms pause between reads, and runs at background I/O
  priority. It is cancelled as soon as the phase leaves Champ Select.

## Arming sequence & safety properties

| Step | What it guarantees |
| --- | --- |
| `start` | Active mod list and resolved `Game` directory |
| `guard_before_planning` | Waits briefly if a closing process is exiting (Reconnect), then refuses if the game is live |
| `restore_previous` | Any patch left by an earlier match is undone first |
| `plan_patch` | Placement computed in memory with zero full-archive copies |
| `guard_before_writing` | Confirms the game did not start during planning |
| `apply_patch` | Writes patched slots in place (shared hosts first, champion WADs last) and preserves timestamps |

Crash recovery backs up every patched slot's original bytes atomically (`.tmp` + rename + `xxh3_64`
verification) outside the game folder and restores them automatically on exit or next launch.