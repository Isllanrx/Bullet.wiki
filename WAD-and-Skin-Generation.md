# WAD and Skin Generation

Bullet generates skins, chromas, forms, and cosmetics directly from the installed League of Legends
archives (`DATA/FINAL/Champions/*.wad.client` and shared WADs) without bundling copyrighted game assets.

## WAD v3.4 Reader, Solver & SIMD Kernels (`bullet-wad`)

- **Full Compression Support:** Reads raw (`0`), gzip (`1`), redirection (`2`), zstd (`3`), and
  zstd-chunked (`4`) entries, including `.subchunktoc` lookup for raw `TEX` headers.
- **Runtime AVX2 `core::arch::asm!` Kernels (`x86_64`):**
  - `xxh3_asm`: 8-lane AVX2 `XXH3_64` accumulator/scramble (~25.6 GB/s, 2.13x faster than scalar).
  - `ascii_asm`: zero-allocation 32-byte/cycle ASCII case-fold + `wad_path_hash` (1.86x faster).
  - `dxt_asm`: AVX2 DXT5 block encoder for texture downscaling fallback (`2.37 ms` for 512x512).
  - `simd::find_zero`, `simd::find_u64_masked`, `simd::find_byte_pair`: AVX2 scans used by the
    `lol.stringtable` (RST) reader and writer (5x, 21x and 15x faster than scalar on real tables).
  - `simd::downsample_bgra_2x`: AVX2 2x2 box filter for DDS mip generation, bit-exact with the
    scalar `(a + b + c + d) >> 2`.
  - Automatic runtime dispatch via `is_x86_feature_detected!("avx2")` with portable Rust fallback
    for macOS (`arm64`/`x86_64`) and non-AVX2 CPUs.
- **Bounds-Checked Parsing (RNF-039):** All TOC offsets, sizes, and unknown compression types return
  typed errors (`WadError::UnsupportedCompression`, `WadError::SizeMismatch`) instead of panicking.
- **`.modpkg` Layer Support:** Reads multi-layer `.modpkg` archives (`all_wads`, `layer_names`,
  `path_map`) with deterministic priority merging alongside `.fantome`, `.zip`, and folder mods.

## Skin, Chroma, Multi-Form & Audio Pipeline (`bullet-classic`)

- **Slot-0 Rebasing (`baseskin_rebase = 12`):** Rebuilds the chosen skin, chroma, or form onto slot
  `0` (`skin0.bin`) while preserving material overrides, linked bins, animations, VFX, and sub-character
  BIN copies across `Map11`/`Map12`/`Map30`/`Map453`.
- **Exalted & Multi-Form `Ctrl+5` Cycles:** Builds form markers, persistent conditions, per-form
  stencil VFX, merged multi-form `.skn`/`.skl` (keeping `BONE_PALETTES_FLAG`), and gear sound switches
  so forms cycle with `Ctrl+5` and persist across movement and spell casts.
- **Looks chosen by skin id** ([#131](https://github.com/Isllanrx/Bullet/pull/131)): animations, effects and parts the game
  picks by skin id are found in the game's files and tied to the ability that explains them. See
  **[Custom and Special Skins: Findings](Custom-and-Special-Skins-Findings)**.
- **Own Form Graph Key:** the generated animation graph lives under its own key,
  `Characters/{alias}/Animations/BulletFormsSkin{skin}`, in
  `data/characters/{alias}/animations/skin{skin}_bulletforms.bin`, and `skin0.bin` points
  `animationGraphData` at it. The stock `Animations/Skin{skin}` entry can no longer shadow the form
  graph, which is what kept `Ctrl+5` from cycling on Elementalist Lux.
- **Localized VO & Multi-Companion Sidecar Merge:** `baseskin::banks` resolves `VO/<locale>/...`
  across `{Champion}.{locale}.wad.client` (`en_US`, `pt_BR`, `zh_CN`, `ko_KR`, etc.) and merges
  sidecar VO events across the main champion and all companions (e.g., Elementalist Lux forms)
  without overwriting the main champion's voice lines: a companion pass merges into the sidecar
  already on disk instead of replacing it.
- **Loading Screen Skin Names (`loading_name`):** Updates `lol.stringtable` (`RST v5` with suffix
  compression) so the selected skin name appears on the loading card for both local and Party picks.
  A built table is reused while its `META/stamp.txt` matches the language WAD (size and
  modification time) and the active picks,
  so re-arming the same pick costs about 1 ms instead of a rebuild.
- **TFT Cosmetics (`tft`):** Builds `bullet_tft_cosmetics` mods remapping `PROP` `.bin` entries for
  Tacticians (`Companions.wad.client`), Booms/Portals (`Global.wad.client`), and Arenas
  (`Map22.wad.client`), armed directly from TFT lobbies without `ChampSelect`.
- **Classic Rift (JADE):** Full support for offset Classic champion/skin IDs (`+60000` / `+60000000`),
  including Party Mode sync.

## Exhaustive Audits (`xtask wadalign-audit` & `xtask skin-audit`)

- `cargo xtask wadalign-audit` validates all 174 champions (9,155 skins/chromas) against the live
  game archives, verifying `dropped=0`, `integrity_errors=0`, and chunk alignment across all skins.
- `cargo xtask skin-audit --forms` validates meshes (`.skn`), skeletons (`.skl`), animations (`.anm`),
  animation graphs, materials, textures (`.tex`/`.dds`), VFX, Wwise audio (`.bnk`/`.wpk`), `Ctrl+5`
  submesh visibility, chromas, HUD/VO links, and WAD packaging integrity.