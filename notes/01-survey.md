# 01: Survey (2026-12-03)

Base game v0 plus update v196608, imported into one `.nup` (the importer keeps the update only; the base is an input to its patch). Survey with `build_ipa_from_nsp.py --survey-only` on Linux.

## Code

| Module | What | Build ID | text / ro / data (MB) |
|---|---|---|---|
| `main` | the game | `a481e5e6a88fdfb77e3bb158c3b89b7b` | 65.3 / 16.1 / 10.8 |
| `subsdk0` | NintendoSDK_movie | `20ddc7f33d8113f6c736225ccd9d15a2` | 3.3 / 1.9 / 0.2 |
| `sdk` | nnSdk | `f6931914435114887d4648aaeeac3f90` | 5.9 / 4.8 / 0.4 |

- 64-bit. SDK 17.5.7. System resource 16 MB (virtual address memory).
- Unity 2022.3.28f1 IL2CPP, CRIWARE, FMOD, NVN.
- Imports `nn::ro`, but the RomFS has no `.nro` / `.nrr`.

## RomFS

9,686 files, 6.80 GB, nearly all under `Data/StreamingAssets`:

| Kind | Files | GB |
|---|---|---|
| UnityFS bundles | 8,982 | 5.55 |
| CRI ACB / AWB sound | 396 / 269 | |
| CRI USM movies | 15 | 0.52 |

## Closest supported games

Same engine line and SDK, both on upstream dev:

- Ace Attorney Investigations Collection (`010005501E68C000`): Unity 2022.3.17f1, SDK 17.5.3.
- FANTASIAN Neo Dimension (`01001BB01E8E2000`): Unity 2022.3.30f1, SDK 17.5.8.

Cult of the Lamb (`01002E7016C46000`, Unity 2022.3.62f3) had the same memory problem as this game.

## Shaders

`shader_split.py` reads them from the files (`unityfs.py`): 39,999 shaders (19,954 vertex, 19,958 pixel, 86 compute, 1 geometry), 39,988 from `Data/` and 11 GLSLC outputs in `main`. No run-time capture needed.

- `shader_files.tsv`: 38 of 9,686 files hold them.
- Full split with `DM_SPLIT_FILES`: 17 s. Targeted split (`DM_SPLIT_TARGETED=1`): 4 s. All four tables identical byte for byte.
- Pack: 287 MB, every shader valid, no `[RED]` line.
