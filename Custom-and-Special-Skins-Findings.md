# Custom and Special Skins: Findings

Why some custom skins did not show up in a match, why a few store skins looked broken, and what is being done about
it. The figures were measured on patch 16.24 with the game on a 5,400 rpm hard disk, unless stated otherwise.

> The fixes named here are open pull requests. They were proven against the installed game and by automated tests, not
> in a real match yet.

## Custom skins

### The plan finished after the game had started ([#125](https://github.com/Isllanrx/Bullet/pull/125))

In a user's log a custom skin of 148 MB took 9 s to plan on a hard disk, and the game process already existed when the
plan ended. Bullet never writes once the game runs, so the skin was refused on every attempt. The work was also thrown
away, so the next match paid for it again.

Plans are now made ahead, while the client is idle, and kept on disk. The key covers the game files, the content of the
mod, the map rules and the version of the planner, so a patch or a changed mod never reuses an old plan. The store holds
at most 1 GiB and always leaves 2 GiB free.

### Large skins lost files ([#129](https://github.com/Isllanrx/Bullet/pull/129))

A file that does not fit its own slot borrows the slot of a file the match does not load. Slots were handed out one file
at a time, so a large skin used up the big ones early and lost the files that came last. The assignment is now made for
all files of a mod together.

| Custom skin | Files lost | Archives touched | Data written |
| --- | --- | --- | --- |
| Zed | 23 to 0 | 24 to 5 | 79.2 MB to 32.1 MB |
| Second large skin | 7 to 0 | 7 | not measured |

571 store skins were planned twice with the new assignment: no file lost, no failure, both runs equal.

### Skins that only bring textures did nothing ([#130](https://github.com/Isllanrx/Bullet/pull/130))

Most textures cannot be written in place and have to move to another slot, and then a BIN has to point at the new place.
A mod with textures only brought no BIN, so nothing was applied. The planner now finds the game's own BINs that name
those files. Three such skins (Camille, Jax, Zed) went from nothing applied to every file placed, in 3 archives.

### One bad mod cancelled the others ([#128](https://github.com/Isllanrx/Bullet/pull/128))

- A mod that cannot be read is left out with one warning that names the mod, the file and the cause. The rest applies.
- A mod with voices of a language that is not installed failed the whole arm. The voices now go to the installed
  language, or stay out.
- Files the game renamed are looked for in every mod, and patch BINs are repaired too.
- A mod is checked right after it is imported, and again only when the mod, the game or the rules change.

### Map mods ([#127](https://github.com/Isllanrx/Bullet/pull/127))

A map mod names materials that the seasonal version of the map may not have: one real mod names 184 and 28 were missing.
They are now added from the game's own files of the same map. When a material exists nowhere, that geometry stays out
with a warning and the match keeps the game's own map.

### Old textures ([#126](https://github.com/Isllanrx/Bullet/pull/126))

The game renamed its textures from `.dds` to `.tex`, so textures of an old mod had names nobody asks for. They are
matched to the current name and converted. BC1, BC3 and BGRA8 are converted without loss.

### What is repaired automatically, and what is not

Repaired: missing links, renamed files, patch BINs that can be written back exactly, old textures, missing map
materials, voices under another language.

Not repaired:

- Names that cannot be found in the current game: 79 of 2,095 for one champion and 7,130 of 17,261 for one map. Those
  textures stay out.
- A model made for a skeleton the game has changed since. It needs the author of the mod.
- A package that describes its BIN changes in a separate data file.

## Special store skins

The game picks some animations, model parts and effects by the **id** of the skin. Bullet shows a skin in the default
slot, so nothing asks for those parts. Rumble's third skin is the case that revealed it: seven animations and the flame
of the first ability are chosen this way.

1,970 store skins were compared: **72 have logic of this kind.** Eight of the skins could not be read in full, so their
entry may be incomplete. The 72 fall into these groups:

| What the game changes by id | Skins |
| --- | --- |
| A condition and the effect table | 20 |
| The whole animation graph, with effects | 12 |
| Only the effect table | 6 |
| A condition, the model and the effects | 6 |
| The model and the effects | 5 |
| Condition, animation graph and effects | 4 |
| Other combinations | 19 |

The fix ([#131](https://github.com/Isllanrx/Bullet/pull/131)) has no list of skins. It reads the installed game, looks
for variants nothing asks for, and connects them to the ability only when the files leave a single explanation:

- **Animations** that nothing uses follow the buff of the one ability that has no variant.
- **Effects on a bone only that skin has** last as long as the buff.
- **Screen effects** that only that skin has, named after an ability, play for the owner while the ability lasts.

When there is no single explanation, the skin stays as it is today and the log says what was found and why it was not
used.

Where the 72 stand, by skin number:

| State | Skins |
| --- | --- |
| Solved from the game's files (7) | Rumble 3, Caitlyn 11, Katarina 12, Pyke 16, Vayne 11, Garen 13/44 |
| The other look is on Ctrl+5; it follows the key, not the ability (18) | Aatrox 33, Akali 61, Caitlyn 22, Evelynn 24, Katarina 29, Master Yi 116, Mordekaiser 13/54, Morgana 26/80, Pyke 45, Renekton 26, Sett 66, Sona 17, Viego 43, Yone 19/58, Zeri 40 |
| Not solved: the special part does not appear, the rest of the skin does (47) | Aatrox 20, Ahri 85, Anivia 17/27, Ashe 17, Brand 4, Cho'Gath 7, Darius 15/64, Dr. Mundo 9, Ekko 19/56, Evelynn 7/15/31, Garen 22/23, Irelia 37, Jax 14, Jhin 5/37, Jinx 20/29/60, Kai'Sa 40/70, Karma 54/70, Kayn 2/20, Kha'Zix 4, Lillia 46, Lucian 8/72, Master Yi 9/11, Olaf 169, Riven 16, Samira 30, Senna 56, Seraphine 1, Udyr 3, Vayne 25/64, Vladimir 5, Yasuo 9/87 |

The 47 are not one problem. A second reading split them:

| What is missing | Skins |
| --- | --- |
| An effect or part shown while a buff, stack count, clip or cast lasts | 16 |
| Animations of the skin that nothing asks for | 12 |
| Entries of the effect table, or parts shown from the start | 10 |
| Skins with levels: the chosen level has to be fixed | 3 |
| Probably nothing: only icons, previews or removed entries differ (Jinx 20/29, Seraphine 1, Aatrox 20, Udyr 3) | 5 |
| Not read yet (Olaf 169) | 1 |

In most of the first group that was checked, the buff and the effect are in the game's files under readable names. The
link between them is not, so a rule has to infer it without touching skins that already work. This is the next step.

**Compared with the game's own skins.** 9,009 generated skins and chromas were compared with the original, field by field
in the skin object and its effect table. Apart from identity data, 216 differ: 194 by the Ctrl+5 cycle and 22 by the
rules above. None is unexplained.

**A finished skin could be lost.** Generating all 9,155 on a hard disk lost 146: another process still held a file just
written, and the last step was not tried again. It now is. The same run ended with none lost.

None of this has been proven in a real match yet.

## The log as evidence

Each step above leaves a line in `%LOCALAPPDATA%\Bullet\logs`: what was planned, what was left out and the reason.
**Support, Export diagnostics** packs those files without personal data. Attach the result to an
[issue](https://github.com/Isllanrx/Bullet/issues) when a skin does not show up.
