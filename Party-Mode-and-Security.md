# Party Mode and Security

## Party Mode (End-to-End Encrypted Sync)

- **Cipher & Key Derivation (`bullet-party`):** Room keys stay strictly on client devices. Skin,
  chroma, form, and profile identity payloads are encrypted with `ChaCha20-Poly1305` (`v=1`) using a
  fresh random nonce per announcement.
- **Supported Modes:** Works across Draft, Ranked, ARAM, Arena, Swiftplay/Quickplay, and Classic
  Rift (JADE), including teammate loading-screen skin names, fast last-second re-arming when a
  teammate swaps picks before launch, and balanced `ux/fonts` pool reservation for 5-stacks.
- **Anti-Replay & Anti-Spoof Validation (S8, S11):**
  - Every `Announcement` binds `member_id` inside the authenticated ciphertext and carries a monotonic
    `seq: u64`. Replayed or out-of-order announcements with a regressed `seq` are rejected locally.
  - Every peer pick is verified against the live match/lobby roster (`PUUID` + `championId`);
    disputed `PUUID` claims drop both conflicting announcements.
- **Hardened Zero-Knowledge Relay (`bullet-relay` & `relay-worker/` — S12):**
  - Enforces `MAX_MEMBERS = 10`, `MAX_MESSAGE_BYTES = 8192`, `JOIN_TIMEOUT = 15s` (closes unjoined
    sockets with WebSocket code `4008`), `CLOSE_REPLACED = 4000`, `CLOSE_ROOM_FULL = 4009`, and
    `MAX_CONNECTIONS_PER_IP = 16` (HTTP `429` / RAII `IpLimiter`).
  - Heartbeat ping every `30s` with a `60s` pong deadline and automatic fallback relay rotation.
  - See [docs/observability.md](https://github.com/Isllanrx/Bullet/blob/dev/docs/observability.md)
    for the full event and close-code table.

## Process, Installer & Compliance Security (S7, S13, RNF-039/055/056)

- **Least Privilege & Per-User Data Isolation (S13):** Bullet runs as a standard user (`asInvoker`).
  The Windows installer writes binaries only under `Program Files\Bullet` and never creates state in
  the elevated installer's `%LOCALAPPDATA%`; per-user folders (`state`, `logs`, `library`,
  `custom_mods`) and `party.json` are created on first launch inside the active desktop user's profile.
- **Verified Installation (`install.ps1` — S7):** Enforces strict 64-hex `SHA256SUMS` verification,
  validates detached `SHA256SUMS.sig`/`.asc` when present, checks Authenticode via
  `Get-AuthenticodeSignature` (aborting on tampered/untrusted signatures), and supports
  `-RequireSigned` / `-ExpectedSigner` for pinned signer verification.
- **Unknown Format Resilience (RNF-039):** Malformed archives, traversal paths, reparse points,
  zip bombs, and unknown WAD compression types fail safely with typed errors without corrupting game files.
- **Zero Telemetry & Data Retention (RNF-055/056):** No analytics, crash reporting, or credentials
  are sent externally; relay state exists solely in volatile RAM during active connections. See
  [docs/security.md](https://github.com/Isllanrx/Bullet/blob/dev/docs/security.md).