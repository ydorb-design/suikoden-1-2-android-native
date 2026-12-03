# 03: Text flicker on Qualcomm's driver (open)

## Symptom

On the Thor's system driver (Qualcomm Adreno Vulkan Driver 512.676, build 69e13475cb), text in the menus and settings screens flickers. Clearest case: the scrolling hint at the bottom of the difficulty select. Once it starts scrolling, its left part drops out on some frames and other frames show only scraps of letters. Static text looked fine until it moved.

Turnip draws the same screens cleanly. No `[RED]` line accompanies it.

## Tried (Extra environment, system driver)

| Setting | Result |
|---|---|
| `DM_VK_PUSH_DESC=0` (the fix for Untitled Goose Game / Sea of Stars on old Qualcomm drivers) | still flickers |
| `DM_VK_UB_DEFER=0`, `DM_VK_GS_FILL=0`, `DM_VK_PUSH_DELTA=0` together | looked fixed on the static screen, flickered again once the text scrolled |
| `DM_VK_VB_FILTER=0` | still flickers |

## Qualcomm-only switches the host turns on by itself (from the log)

`DM_VK_VIN_DYN=0`, `DM_VK_PREWARM=0`, `DM_VK_DYN_FILTER=0`, `DM_VK_DEPTH_ONLY_BLEND=1` (drivers before 512.800), `DM_VK_PUSH_DELTA=1`, `DM_VK_GS_FILL=1`, `DM_VK_IMG_DECL=0`.

## Not tried yet

`DM_VK_WORKER=0`, and flipping `DM_VK_VIN_DYN`, `DM_VK_DYN_FILTER`, `DM_VK_DEPTH_ONLY_BLEND` or `DM_VK_IMG_DECL` one at a time.

Decision (2026-12-03): list it as Open in the upstream note and move on; Turnip is clean.
