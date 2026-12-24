# What's New in 1.24 to 1.30

Bullet works again since 1.24. The warning published with 1.23 (a match closed with an integrity violation) no longer
applies.

## 1.30

- **The skin loads on the first attempt on a slow drive.** Preparing the files no longer loses the race against the
  start of the game when the game is on a hard disk.
- **Large custom skins** keep a slot for the champion's base data and no longer fail while they are being split.
- **Generated skins come first.** A skin is generated from the installed game before an old library package is used.
- **Modes without a normal champion select** (Swiftplay, Quickplay, Brawl) keep the skin that was armed in the lobby.
- **GitHub star check every five days** instead of on every start.
- **Party.** The in-client Join button joins the party, picks survive a reconnect, and a teammate's pick never replaces
  your own skin.

## 1.28 and 1.29

- Bullet's window and the in-client panel use the palette, typography and square corners of the League client.
- The permission prompt is shown once, and the party badge no longer breaks the layout.

## 1.27

- The game folder seen while the game runs is remembered, so the next start prepares the right files even when the
  installation is not in a known place ([#102](https://github.com/Isllanrx/Bullet/issues/102)).

## 1.26

- Arming no longer reads the original files again. TFT picks work with nothing equipped. The in-client panel fits its
  window.

## 1.25

- **Abandoned arms no longer leave game files prepared.** This was one cause of "works for some people, not for
  others" ([#102](https://github.com/Isllanrx/Bullet/issues/102)): an arm that was given up left a state the next one
  could not undo.
- TFT cosmetics reach the match.
- In-client tools, all of them optional.

## 1.24

- The on-disk provider is functional again, and prepared copies found dirty are repaired instead of refusing every arm.

## In review, not released yet

These changes are open pull requests. They were tested against the installed game, **not in a real match yet**.

| Pull request | What changes |
| --- | --- |
| [#125](https://github.com/Isllanrx/Bullet/pull/125) | Custom skins are planned ahead and the plan is kept on disk |
| [#129](https://github.com/Isllanrx/Bullet/pull/129) | Large custom skins keep every file the game loads |
| [#130](https://github.com/Isllanrx/Bullet/pull/130) | Custom skins that only bring textures are applied |
| [#128](https://github.com/Isllanrx/Bullet/pull/128) | One bad mod no longer cancels the others; old mods are repaired in full |
| [#127](https://github.com/Isllanrx/Bullet/pull/127) | Map mods get the materials they need |
| [#126](https://github.com/Isllanrx/Bullet/pull/126) | Old `.dds` textures are converted to the current format and names |

What was found and measured for each one is in [Custom and Special Skins: Findings](Custom-and-Special-Skins-Findings).
