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

The fix in development has no list of skins. It reads the installed game, looks for variants nothing asks for, and
connects them to the ability only when the files leave a single explanation. When they do not, the skin stays as it is
today and the log says what was found and why it was not used. Most of the 72 are not covered yet.

## The log as evidence

Each step above leaves a line in `%LOCALAPPDATA%\Bullet\logs`: what was planned, what was left out and the reason.
**Support, Export diagnostics** packs those files without personal data. Attach the result to an
[issue](https://github.com/Isllanrx/Bullet/issues) when a skin does not show up.
