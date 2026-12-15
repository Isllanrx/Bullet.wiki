# Installation and CLI

> **Full Setup Walkthrough:** The complete step-by-step installation tutorial is available inside our official Discord server: **[discord.gg/e2dH2nUjd9](https://discord.gg/e2dH2nUjd9)**.

## Windows (10 & 11 x64)

### Option 1 — Installer

Download `Bullet-Setup-x64.exe` from **[GitHub Releases](https://github.com/Isllanrx/Bullet/releases/latest)** and run it. No external mod manager or Pengu Loader is required: Bullet uses its built-in OnDisk WAD alignment engine. The release build asks for administrator rights when it starts. On first launch it creates its per-user state and log folders inside `%LOCALAPPDATA%\Bullet`, so nothing depends on the installer having run as that user.

### Option 2 — PowerShell CLI

```powershell
irm https://raw.githubusercontent.com/Isllanrx/Bullet/main/install.ps1 | iex
```

`install.ps1` downloads `SHA256SUMS` (and `SHA256SUMS.sig`/`.asc` when published), verifies the 64-hex SHA-256 digest and Authenticode status before execution, and supports `-RequireSigned` and `-ExpectedSigner` to pin a code-signing certificate.

### Option 3 — Cargo CLI

```powershell
cargo install --git https://github.com/Isllanrx/Bullet.git bullet-app --locked
```

---

## macOS (Intel `x86_64` & Apple Silicon `M1`–`M4`)

Bullet includes a built-in 64-bit Mach-O patcher for macOS (`CPU_TYPE_X86_64` and `CPU_TYPE_ARM64`). Install and launch directly from **Terminal**:

```bash
command -v cargo >/dev/null 2>&1 || curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y && source "$HOME/.cargo/env"; cargo install --git https://github.com/Isllanrx/Bullet.git bullet-app --locked && bullet
```

To enable Bullet's **In-Client Carousel** on macOS, launch League of Legends with Chromium remote debugging enabled:

```bash
open -a "League of Legends" --args --remote-debugging-port=46359
```

---

## Building & Verifying from Source

```powershell
cargo xtask check
cargo xtask package
cargo xtask installer
```

- `cargo xtask check` runs the workspace code-quality sweep (zero unhandled `Result`s, zero comments, 400-line / 5-file-per-directory limits), `cargo fmt --check`, `cargo clippy -D warnings`, and the full `cargo test` suite.
- `cargo xtask package` builds optimized release binaries (`bullet` and `bullet-relay`) with reproducible path remapping and writes `dist/SHA256SUMS`.