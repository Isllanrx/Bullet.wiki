# What's New in 1.21

Bullet 1.21 brings TFT cosmetics, makes the skin land on the first try, fixes Elementalist Lux and
other multi-form skins, and stops the League client from stuttering while Bullet prepares a match.
Download it from **[GitHub Releases](https://github.com/Isllanrx/Bullet/releases/latest)**.

## New

- **TFT cosmetics.** Pick a Tactician, Boom, Portal and Arena from the new TFT tab of the in-client
  UI; they are armed straight from the TFT lobby, with no champion select. Standalone TFT clients
  (`TFTClient.exe`, `TFTClientUx.exe`) are recognised. See
  [WAD and Skin Generation](WAD-and-Skin-Generation).
- **Every client language, including Tencent (WeGame).** Fonts and Wwise audio banks are borrowed
  from the slots the installed client locale does not use, so heavy skins fit on `en_US`, `pt_BR`,
  `zh_CN`, `ko_KR` and every other locale. WeGame's `LeagueClient/lockfile` is found automatically.
  See [On-Disk Injection](On-Disk-Injection).
- **Faster on every CPU with AVX2.** Hashing, the checksum solver, texture encoding, mip generation
  and the loading-screen name table use AVX2 kernels, with a portable fallback elsewhere.

## Fixed

- **The skin applies on the first try.** Builds abandoned by a carousel change are cancelled, caches
  are warmed at startup, large chunks compress faster and are kept on disk between sessions, and
  rewritten `.bin` files skip recompression.
- **Reconnect.** Changing the skin on the reconnect screen re-arms it in time.
- **Elementalist Lux.** Her voice lines are back (a companion form no longer overwrites them), and
  `Ctrl+5` cycles her forms again: the form animation graph now has its own key, which the stock
  graph cannot shadow. Viego 43 and other multi-form skins load whole.
- **Map-aware audio and voice-over.** Summoner's Rift never borrows ARAM-only banks, and
  voice-over follows the client language.
- **Loading screen.** The chosen skin name shows on the loading card in every language.
- **No client stutter.** Bullet no longer reads game files while the client opens or sits in the
  lobby. The read-ahead of the champion's files runs only in champion select, capped at 192 MiB at
  background disk priority, and the in-client UI loads its large catalogs only when they are used.

## Security

- **Party.** Every party message carries a monotonic sequence number, so a replayed older message
  is dropped.
- **Relay.** A socket that does not join a room within 15 s is closed with code `4008`, and one IP
  address can hold at most 16 connections.
- **Install.** `install.ps1` checks the release before running it, and the per-user data folders are
  created on first start. See [Party Mode and Security](Party-Mode-and-Security) and
  [Installation and CLI](Installation-and-CLI).

## If something looks wrong

On-disk injection writes into `DATA/FINAL/` while a match is armed and restores it afterwards. If a
crash ever leaves the game inconsistent, use **League of Legends -> Settings -> Repair**. Report
problems on [GitHub Issues](https://github.com/Isllanrx/Bullet/issues) or in the
[Discord](https://discord.gg/e2dH2nUjd9), with the log from `%LOCALAPPDATA%\Bullet\logs`.
