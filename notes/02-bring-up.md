# 02: Bring-up on the AYN Thor (2026-12-03)

Test app `dev.nxnative.android.peanutstest` (`-PnxPackEngine=fake`), built from a branch on upstream `dev` (commit `9a70c62985c8`), pack built on Linux. AYN Thor: Snapdragon 8 Gen 2 (Adreno 740), 12 GB, Android 13.

## First boot: crash within seconds

With the provisional profile (survey's guess: 5 GB block, 3.2 GB application pool) the game crashed about 5 s in, on both drivers:

- `[mem] alias region mapped up to +4.26 GB (alias region 4.38 GB)`: Unity's address regions had nearly filled the alias region.
- `[RED] texture object invalid while recording` four times, `[RED] vk: NVN format 0 / 0xf21 has no Vulkan format`.
- `CRASH sig=11 pc=main+0x9df3e4` (SEGV_MAPERR).

Same pattern as Cult of the Lamb's note (title not drawing, invalid texture objects, crash with the hardware pool).

## Fix: a 1 GB pool

Took Ace Attorney Investigations Collection's and Cult of the Lamb's layout in `game.tsv`:

```
mem_reserve    0x140000000
mem_alias      0x118000000
mem_stack      0x10000000
app_pool       0x40000000
sys_resource   0x1000000
mem_map_limit  off
```

`mem_map_limit off` was copied from Cult of the Lamb; not tried with it on.

Also added `depth_mode zero` (log: `[nvn] depth mode near=0`).

## Runs after the fix

| Driver | Length | Result |
|---|---|---|
| Turnip Gen8 V39-patched (Mesa 27.0.0-devel, git-2648b2059f) | about 11 min | title, difficulty select, name entry, Suikoden I opening and menus, start of Suikoden II. 30 fps, no crash, no real `[RED]` lines. Alias region mapped peaked at 1.00 GB of the 1 GB pool |
| Qualcomm system driver (build 69e13475cb) | about 5 min | title, Suikoden I, menus. 30 fps, no crash. Text flicker, see [03](03-qualcomm-text-flicker.md) |

- The game asks for present interval 2 itself, so 30 fps is its own pacing. No frame-rate cap offered or measured.
- Each run from a fresh cache (`temp/01004BD017080000` deleted), keys pulled per driver for the PR.
- Not checked: battles, saving, later scenes, frame times and game speed.
