# Party Mode and Security

## Party Mode (End-to-End Encrypted Sync)

- **Key Exchange & Cipher (`bullet-party`):** Lobby members exchange ephemeral `X25519` keys and encrypt skin, chroma, form, and profile identity payloads using `XChaCha20-Poly1305`.
- **Zero-Knowledge Relay (`relay-worker/` & `bullet-relay`):** The relay (hosted on Cloudflare Workers with Durable Objects, or self-hosted via `bullet-relay`) forwards encrypted frames between room members without inspecting or storing plaintext skin/identity choices.
- **Header Token Auth:** Relay connections authenticate using the `x-bullet-relay-token` request header rather than query-string secrets.
- **Identity Sanitization (`IdentityLoadout`):** Incoming icons, borders, banners, titles, and tokens are strictly validated against XSS, CSS injection, and path traversal before rendering.

## Release Integrity & Verification

- **Signed Checksums:** Official releases publish `SHA256SUMS`, an Ed25519 signature (`SHA256SUMS.sig`), and a GitHub build provenance attestation.
- **Verified Self-Update:** Bullet verifies the Ed25519 signature against the pinned release public key and re-hashes the staged installer before launching it.
- **GitHub StarGate:** Verifies repository star status via GitHub OAuth Device Flow without storing or logging user credentials in plaintext.
- **No Telemetry:** Bullet collects zero analytics or usage telemetry; all logs and match statistics (`state/skin_stats.json`) stay locally on your machine.
