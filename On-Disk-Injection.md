# On-Disk Injection (`bullet-inject::wadalign`)

Bullet's primary injection provider writes the chosen skin **into the game's own WAD archives**,
before the game process starts, and restores them afterwards. There is no in-game DLL of our own and
no suspended process: the game simply reads files that already hold the skin.

> **What this means for your installation.** Files under `DATA/FINAL/` are modified while a match is
> armed and restored when it ends. If anything ever leaves them inconsistent — a crash at the wrong
> moment, or two skin tools armed at once — the Riot Client's own file verifier is the way back:
> **League of Legends → Settings → Repair**. It revalidates the installation and re-downloads only
> the blocks that differ.

## The constraint: the table of contents never changes

A WAD archive's table of contents records, for every entry, its offset, compressed size,
uncompressed size and an `XXH3_64` checksum of the stored bytes. The game refuses an archive whose
table does not describe its contents.

So Bullet never rewrites the table. A slot's replacement payload is built to occupy **exactly** the
original compressed size, and 32 bytes inside a skippable `zstd` frame are solved so that
`xxh3_64(chunk)` equals the checksum the table already records. The game reads new content through
an unchanged table.

## Why the swap happens in `skin0.bin`

A player who does not own a skin is sent `SkinID(0)` by the server — this is visible in the game's
own log. Overriding a higher skin slot therefore changes nothing. The swap has to happen in what
slot 0 loads.

Bullet replaces the champion's `data/characters/<champion>/skins/skin0.bin` with a `PROP` v3 stub
that carries dependency links and no objects of its own. Those links point at the real skin's parts,
hosted in donor slots elsewhere. The stub is padded to the slot's exact uncompressed size with
synthetic objects, so it still parses and still matches the table.

## Donor slots

Parts that do not fit their own slot are hosted in a curated set of slots inside
`Global.wad.client` — assets a match never loads. Every candidate is re-checked against the live
table of contents before use, and only `Global.wad.client` may lend one, so an archive the interface
loads is never borrowed from.

A part that finds no slot large enough is left out and the game keeps its own asset for it. The log
names each one with its size, so a skin that loads with base pieces is diagnosable rather than
mysterious.

## Arming sequence

Arming is a named sequence; each step logs its own duration, so a failure names the step rather than
only an error:

| Step | What it guarantees |
| --- | --- |
| `start` | the mod list and game folder in use |
| `guard_before_planning` | the game process does not exist yet |
| `restore_previous` | a patch left by an earlier match is undone first |
| `plan_patch` | the placement is computed in memory, with no overlay archive written |
| `guard_before_writing` | the game did not start while planning |
| `apply_patch` | the slots are written in place, in bytes and milliseconds |

Write order is deliberate: `Global.wad.client` first, other shared hosts next, champion archives
last; restoring walks the same order in reverse and stops at the first slot that does not restore.

## Safety properties

- **Never while the game runs.** Arming refuses to write once the game process exists, and refuses
  again if the game starts during planning. A patch already in place is left alone until the match
  ends.
- **One writer at a time.** Applying and restoring are serialized, and a patch is only undone if it
  is still the one the game's files carry. A newer patch is never undone by an older arming's
  cleanup.
- **Timestamps preserved.** Every archive's modification time is restored after a write and after a
  restore, because the launcher reads modification time and size when deciding whether to repair.
- **Crash recovery.** The original bytes of every patched slot are kept outside the game folder,
  with a manifest, and are restored on the next start. That state is only cleared once every slot is
  accounted for.
- **Nothing is read back from disk to plan.** The placement is computed from the mod's entries in
  memory, so arming does not copy or rewrite whole archives — which matters most when the game is
  installed on a mechanical drive.

## Provider order

On-disk is the primary provider. The injection provider can be chosen explicitly, and the other
providers remain as fallbacks; the active one is logged at startup.
