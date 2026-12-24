# Bullet Technical Wiki

> [!NOTE]
> Bullet works again since 1.24. The "not functional" warning published with 1.23 no longer applies. Current version: **1.30**. See [What's New in 1.24 to 1.30](Whats-New-1.30).

Welcome to the official technical documentation for **Bullet** — an open-source League of Legends skin changer, chroma & form selector, TFT cosmetic unlocker, and custom mod manager written in **Rust**.

> **Full Installation Tutorial & Setup Guide:**
> Join our official Discord server at **[discord.gg/e2dH2nUjd9](https://discord.gg/e2dH2nUjd9)** for the complete step-by-step installation tutorial and community support.

## Layer-by-Layer Documentation

### Getting Started
- **[What's New in 1.24 to 1.30](Whats-New-1.30)** — functional on-disk provider, skins on the first attempt on hard disks, TFT in match, client design, and the custom skin fixes in review.
- **[What's New in 1.23](Whats-New-1.23)** — not functional warning (solved in 1.24), full loading for hard disks, faster first arm of a new skin, diagnosable logs.
- **[What's New in 1.21](Whats-New-1.21)** — TFT cosmetics, first-try arming, Elementalist Lux voice and `Ctrl+5`, no client stutter, party and relay hardening.
- **[Installation and CLI](Installation-and-CLI)** — Windows installer, PowerShell CLI, macOS Intel & Apple Silicon CLI, and building from source.

### Core & Application Architecture
- **[Architecture](Architecture)** — Multi-crate Rust workspace, dependency boundaries, `Supervisor` + `tokio::sync::watch` concurrency, structured logging policy, and `xtask` quality gates.
- **[Core State and Domain](Core-State-and-Domain)** — `bullet-core`: `AppState`, named transitions, `GamePhase`, `SelectionOrigin`, `IdentityLoadout` sanitization, and `OverlayCommand`.
- **[Domain Rules and Glossary](Domain-Rules-and-Glossary)** — Selection precedence (Manual > Preset > Historic > Random), Classic Rift (JADE) ID offsets, patch-compatibility theory (redirect vs content mods), and terminology glossary.

### Client, Assets & Overlay Methodology
- **[LCU Integration and UI Modes](LCU-Integration-and-UI-Modes)** — `bullet-lcu` & `bullet-platform`: universal lockfile + cmdline discovery (all Riot regions & WeGame), WebSocket/REST sync, skin registration, Slint desktop window vs In-Client mode, and dynamic i18n.
- **[WAD and Skin Generation](WAD-and-Skin-Generation)** — `bullet-wad` & `bullet-classic`: WAD v3.4 parser/writer, `.bin` (`PROP`) rebasing, slot-0 skin generation, Exalted/multi-form `keep_default_visible` (`Ctrl+5`), loading-screen `RST v5` names, TFT cosmetics, Classic Rift (JADE), and 12-domain skin audits.
- **[Overlay Pipeline and Mod Compat](Overlay-Pipeline-and-Mod-Compat)** — `bullet-inject` & `bullet-app`: parallel `mmap` game WAD indexing, incremental `OverlayBuilder`, `OverlayCache`, `safe_extract_zip`, custom mod repair (`mod_compat`), debounced arming, match stats (`skin_stats.json`), and redacted diagnostics.
- **[On-Disk Injection](On-Disk-Injection)** — The default injection provider: the skin is written into the game's own WAD archives with their tables of contents unchanged, the `skin0.bin` dependency stub, donor slots in `Global.wad.client`, the named arming sequence, and crash recovery.
- **[Custom and Special Skins: Findings](Custom-and-Special-Skins-Findings)** — why some custom and store skins failed, what was measured, what is repaired automatically and what is not.

### Platform & Security
- **[macOS Support](macOS-Support)** — OS-isolated `#[cfg(target_os = "macos")]` architecture, `.app` bundle discovery, Mach-O build stamp hashing, main-thread AppKit/Slint event loop, and built-in 64-bit Mach-O patcher (`x86_64` & `arm64`).
- **[Party Mode and Security](Party-Mode-and-Security)** — `bullet-party`, `bullet-relay` & `relay-worker/`: E2EE `X25519` + `XChaCha20-Poly1305` sync, Cloudflare Durable Object relay, anti-spoof validation, Ed25519-signed updates, threat model, and zero telemetry.
