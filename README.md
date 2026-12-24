# Remove Target Triangles — Ocarina of Time (Switch 2)

A lightweight, asset-free ExeFS code mod for *The Legend of Zelda: Ocarina of Time* (Nintendo Switch 2) that **removes the visual targeting triangles** on all ZL-lockable targets (enemies, NPCs, signposts, and objects) while keeping **Navi** and all **ZL gameplay behavior** completely unchanged.

## Features
- **No Target Triangles (Active & Passive):** Removes both the active ZL lock-on triangles and the passive pre-lock-on floating indicator across all target types.
- **ZL Unchanged:** Navi still flies to targets and glows normally; ZL camera lock-on, strafing, shield/combat alignment, target switching, and interaction prompts behave identically.
- **ExeFS-Only:** No RomFS assets, texture swaps, or layout edits required — fully compatible with RomFS HUD and texture mods.

## Supported Versions
| Game | Title ID | Version | NSO Build ID | Source Patch | Compiled IPS32 |
|---|---|---|---|---|---|
| The Legend of Zelda: Ocarina of Time (Switch 2) | `0400486024DEC000` | **1.1.1** (`v131072`) | `E0F3CCFAF50065AE4EA01EB5AEB13B1A45DA3348` | [src/1.1.1.pchtxt](src/1.1.1.pchtxt) | `E0F3CCFAF50065AE4EA01EB5AEB13B1A45DA3348.ips` |

## Installation

### Longshot (v4.3+)
Longshot v4.3+ natively applies ExeFS `.pchtxt` patches during build:
1. Open your Longshot profile's `mods/` folder (e.g. `Longshot/data/profiles/default/mods/`).
2. Extract the `RemoveTargetTriangles/` folder from the release zip into `mods/` (so you have `mods/RemoveTargetTriangles/exefs/1.1.1.pchtxt`).
3. Open **Longshot Launcher** → **Mods** tab, enable **RemoveTargetTriangles**, and rebuild when prompted so Longshot recompiles the patched functions into the game executable.

### Other Recomps **(Not Maintained)**:
It should work on other recomp projects if the game version is the same and ExeFS patching is supported. Other versions are not supported.

## How It Works
The targeting triangles are rendered by two visual systems, both of which are cleanly suppressed in 3 inline ARM64 instructions (12 bytes total, no code cave):

1. **3D Active Lock-On VFX (`main+0x00210C50`, VMA `0x80230c50`):** Replaces `ldr x0, [x20, #0x8a8]` with `b 0x80230d24` to skip emitting the `Cursor_LockOn` (`0x09`) and `Cursor_LockOn_FromTheBottom` (`0x0a`) system effects while still running the cursor transform calculation (`0x80230d24..0x80230eb4`) so Navi and `QueryAttentionSystemLockOnCursorInfo` remain unaffected.
2. **3D Passive Pre-Lock-On VFX (`main+0x002110C4`, VMA `0x802310c4`):** Replaces `cbnz x8, 0x80231a48` with `nop` to skip emitting `Cursor_NextLockOnTarget` (`0x0b`) while preserving actor reference-count cleanup.
3. **2D Lock-On UI (`UIAttentionLockOnScreen`, `main+0x033D4760`, VMA `0x833f4760`):** Inside `sub_833f45c0` (called on `onOpen` and every frame in `onUpdate`), replaces `tbz w8, #0x0, 0x833f4784` with `b 0x833f4784`, routing `N_PosRoot_00` to its native off-screen `setVisible(false)` path.
