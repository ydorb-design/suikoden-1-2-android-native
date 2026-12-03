# Suikoden I&II HD Remaster on Peanuts Native

Notes for bringing up Suikoden I&II HD Remaster Gate Rune and Dunan Unification Wars (Switch 1, KONAMI) in
[Peanuts Native](https://github.com/igawa6/peanuts-native), aiming for a new-game pull request upstream.

This repo holds notes and a copy of the hand-written profile files. It never holds game files, keys, firmware,
`.nup` files, packs, APKs, shader tables built from the game, or logs.

## Status

- Survey: done. See [notes/01-survey.md](notes/01-survey.md).
- Bring-up: plays on the AYN Thor at 30 fps on Turnip and on the system driver, after a memory layout fix. See [notes/02-bring-up.md](notes/02-bring-up.md).
- Open: text flickers in menus on Qualcomm's own driver only. See [notes/03-qualcomm-text-flicker.md](notes/03-qualcomm-text-flicker.md).
- Upstream: profile pushed to the fork, branch [`suikoden-profile`](https://github.com/ydorb-design/peanuts-native/tree/suikoden-profile); PR to `dev`: [igawa6/peanuts-native#1540](https://github.com/igawa6/peanuts-native/pull/1540) (opened 2026-12-03).

## Game

| | |
|---|---|
| Title ID | `01004BD017080000` |
| Update | `01004BD017080800`, version 196608 (shown in game as 1.0.3) |
| main build ID | `a481e5e6a88fdfb77e3bb158c3b89b7b` |
| SDK | 17.5.7 |
| Engine | Unity 2022.3.28f1 IL2CPP, CRIWARE, FMOD |
| Graphics | NVN, 39,999 shaders read from the game files |

## Files here

- [profile/game-keys.tsv](profile/game-keys.tsv): the hand-written part of `dm/games/01004BD017080000/game.tsv`.
- [profile/README.md](profile/README.md): the game note for `dm/games/01004BD017080000/README.md`.
