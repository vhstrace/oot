# The Legend of Zelda: Ocarina of Time (US) GameShark codes

GameShark codes only. Patches (BPS, from C source diffs) are in
`oot_patches.md`. Each entry has codes for US 1.0 (**Codes (US 1.0):**)
and, where checked, US 1.2 (Rev 2) (**Codes for US 1.2 (Rev 2):**).
The codes are different for each version. Addresses come from the
matching builds' maps (`oot-ntsc-1.0.map`, `oot-ntsc-1.2.map`) and the C
headers. See `.claude/CLAUDE.md` for the rules. Newest entry last.

## Link runs twice as fast

**Codes (US 1.0):** `D1394A8A 42C8` + `81394A8A 4248` + `D139EB8E 42C8` + `8139EB8E 4248` + `D139EBC2 42C8` + `8139EBC2 4248` + `D139EEDE 42C8` + `8139EEDE 4248` + `D13ABAA4 3E0F` + `813ABAA4 3E8F`
**Codes for US 1.2 (Rev 2):** `D1395276 42C8` + `81395276 4248` + `D139F3C2 42C8` + `8139F3C2 4248` + `D139F3F6 42C8` + `8139F3F6 4248` + `D139F712 42C8` + `8139F712 4248` + `D13AC324 3E0F` + `813AC324 3E8F`
**Patch version:** see "Link runs twice as fast" in `oot_patches.md`
**Recorded:** 2026-12-05 02:52:44

**Mechanism:** The patch (`link-runs-twice-as-fast.diff`) doubles the target
speed and the speed cap in `ovl_player_actor/z_player.c`. This code
makes the same changes in RAM:

- `R_RUN_SPEED_LIMIT / 100.0f` becomes `/ 50.0f` in four places. Each is
  a `lui at,0x42C8` (100.0f) that becomes `lui at,0x4248` (50.0f): three
  in `Player_ProcessSceneCollision` and one in `func_8083DFE0`.
- The `0.14f` constant in `Player_CalcSpeedAndYawFromControlStick`
  becomes `0.28f` (rodata word 0x3E0F5C29 to 0x3E8F5C29; only the upper
  halfword changes). That function is the only user of this constant.

**Evidence:** VRAM addresses are from the ELF; RAM = VRAM - 0x004A7660. All five
original words were read in RAM from save states (title demo and Link's
house) and match. 5 writes, 10 lines with checks. Original and new words (VRAM from
`oot-ntsc-1.0.map` and the ELF; RAM is where the code writes):

```
player 0x8083c0e8 -> RAM 0x80394a88: 3c0142c8 lui at,0x42c8 => 3c014248 lui at,0x4248
player 0x808461ec -> RAM 0x8039eb8c: 3c0142c8 lui at,0x42c8 => 3c014248 lui at,0x4248
player 0x80846220 -> RAM 0x8039ebc0: 3c0142c8 lui at,0x42c8 => 3c014248 lui at,0x4248
player 0x8084653c -> RAM 0x8039eedc: 3c0142c8 lui at,0x42c8 => 3c014248 lui at,0x4248
player 0x80853104 -> RAM 0x803abaa4: 3e0f5c29 .word 0x3e0f5c29 => 3e8f5c29 .word 0x3e8f5c29
```

**US 1.2 evidence:** The function's instructions are the same as in 1.0
apart from addresses and call targets (both builds' ELF files compared),
and each original word matches. The 0.14f constant is at 0x808531D4 in
1.2 (read by the same `lwc1 $f6` in
`Player_CalcSpeedAndYawFromControlStick`). 5 writes, 10 lines with
checks. From the matching 1.2 build (`VERSION=ntsc-1.2 REGION=US`):

```
player 0x8083c124 -> RAM 0x80395274: 3c0142c8 lui at,0x42c8 => 3c014248 lui at,0x4248
player 0x80846270 -> RAM 0x8039f3c0: 3c0142c8 lui at,0x42c8 => 3c014248 lui at,0x4248
player 0x808462a4 -> RAM 0x8039f3f4: 3c0142c8 lui at,0x42c8 => 3c014248 lui at,0x4248
player 0x808465c0 -> RAM 0x8039f710: 3c0142c8 lui at,0x42c8 => 3c014248 lui at,0x4248
player 0x808531d4 -> RAM 0x803ac324: 3e0f5c29 .word 0x3e0f5c29 => 3e8f5c29 .word 0x3e8f5c29
```

**Revisions:** US NTSC 1.0 and US 1.2 (Rev 2), each with its own codes.
1.1 not checked.

**Caveats:**

- Not tested.
- Changes instructions in the player overlay (`ovl_player_actor`). It
  only works while that overlay is loaded at 0x80388B60 (the
  `sKaleidoAreaPtr` buffer, set by `Play_Init`; measured on 2026-12-05
  in the title demo and in Link's house, the same both times). The pause
  menu uses the same RAM. The D1 checks stop the code from writing into
  it, and the code applies again when the player overlay comes back.
  Some of the original words are relocated at load time, so the D1
  values were read from RAM in a save state, not from the ROM. The N64's
  instruction cache and emulator recompilers can delay or hide the
  change.
- In US 1.2 the player overlay loads at 0x80389310. This was measured
  only in the title demo on 2026-12-05 (in 1.0 the title demo and
  Link's house gave the same address).

## The game runs at half speed

**Codes (US 1.0):** `D10A1644 A040` + `810A1644 ACA2` + `D10A1646 0010` + `810A1646 000C` + `D10A1654 A04D` + `810A1654 000D` + `D10A1656 0011` + `810A1656 6840` + `D10A1658 ACA2` + `810A1658 A44D` + `D10A165A 000C` + `810A165A 0010`
**Codes for US 1.2 (Rev 2):** `D10A1D1C A040` + `810A1D1C ACA2` + `D10A1D1E 0010` + `810A1D1E 000C` + `D10A1D34 A04D` + `810A1D34 000D` + `D10A1D36 0011` + `810A1D36 6840` + `D10A1D38 ACA2` + `810A1D38 A44D` + `D10A1D3A 000C` + `810A1D3A 0010`
**Patch version:** see "The game runs at half speed" in `oot_patches.md`
**Recorded:** 2026-12-05 02:52:49

**Mechanism:** `Graph_TaskSet00` (`src/code/graph.c`) does
`cfb->updateRate = R_UPDATE_RATE;`. The patch makes it
`R_UPDATE_RATE * 2`. The compiled code stores `unk_10 = 0` with
`sb zero,16(v0)` and `updateRate` with `sb t5,17(v0)`. This code moves
`sw v0,12(a1)` (`scTask->framebuffer = cfb`) up into the first slot,
doubles `t5` with `sll t5,t5,1`, and stores `unk_10` and `updateRate`
together with one `sh t5,16(v0)` (the high byte is 0).

**Evidence:** `Graph_TaskSet00` in `code` (map). `cfb` is in `v0`, the task in
`a1`, `R_UPDATE_RATE` is `lh t5,272(t4)`. 6 writes, 12 lines with checks. Original and new words (VRAM from
`oot-ntsc-1.0.map` and the ELF; RAM is where the code writes):

```
code 0x800a1644 -> RAM 0x800a1644: a0400010 sb zero,16(v0) => aca2000c sw v0,12(a1)
code 0x800a1654 -> RAM 0x800a1654: a04d0011 sb t5,17(v0) => 000d6840 sll t5,t5,0x1
code 0x800a1658 -> RAM 0x800a1658: aca2000c sw v0,12(a1) => a44d0010 sh t5,16(v0)
```

**US 1.2 evidence:** In 1.2, `Graph_TaskSet00` also stores `xScale` and
`yScale` (`#if OOT_VERSION >= PAL_1_0`), so the code around the store is
in a different order: `sb zero,16(v0)` is at 0x800A1D1C, `lh t5,272(t4)`
at 0x800A1D30, `sb t5,17(v0)` at 0x800A1D34 and `sw v0,12(a1)` at
0x800A1D38. The instructions between them don't change `a1` or `v0`. The
same change as in 1.0 fits. 6 writes, 12 lines with checks. From the
matching 1.2 build (`VERSION=ntsc-1.2 REGION=US`):

```
code 0x800a1d1c -> RAM 0x800a1d1c: a0400010 sb zero,16(v0) => aca2000c sw v0,12(a1)
code 0x800a1d34 -> RAM 0x800a1d34: a04d0011 sb t5,17(v0) => 000d6840 sll t5,t5,0x1
code 0x800a1d38 -> RAM 0x800a1d38: aca2000c sw v0,12(a1) => a44d0010 sh t5,16(v0)
```

**Revisions:** US NTSC 1.0 and US 1.2 (Rev 2), each with its own codes.
1.1 not checked.

**Caveats:**

- Not tested.
- Changes instructions in `code`, which is always loaded at the same
  address. Each write has a D1 line that checks the original value
  first. The N64's instruction cache can keep running the old
  instructions for a short time. Emulators with a recompiler (dynarec)
  may not see the change; if the code does nothing, try an interpreter
  core.
- The 1.5x and up-to-3x codes change the same instructions. Use only one
  of the three.

## The game runs 1.5 times as fast

**Codes (US 1.0):** `D10A1644 A040` + `810A1644 ACA2` + `D10A1646 0010` + `810A1646 000C` + `D10A1654 A04D` + `810A1654 25AD` + `D10A1656 0011` + `810A1656 FFFF` + `D10A1658 ACA2` + `810A1658 A44D` + `D10A165A 000C` + `810A165A 0010`
**Codes for US 1.2 (Rev 2):** `D10A1D1C A040` + `810A1D1C ACA2` + `D10A1D1E 0010` + `810A1D1E 000C` + `D10A1D34 A04D` + `810A1D34 25AD` + `D10A1D36 0011` + `810A1D36 FFFF` + `D10A1D38 ACA2` + `810A1D38 A44D` + `D10A1D3A 000C` + `810A1D3A 0010`
**Patch version:** see "The game runs 1.5 times as fast" in `oot_patches.md`
**Recorded:** 2026-12-05 02:52:49

**Mechanism:** Same place as "The game runs at half speed": the patch makes
`cfb->updateRate = R_UPDATE_RATE - 1;` in `Graph_TaskSet00`. This code
moves `sw v0,12(a1)` up, uses `addiu t5,t5,-1`, and stores `unk_10` and
`updateRate` together with one `sh t5,16(v0)`.

**Evidence:** `Graph_TaskSet00` in `code` (map). During play `R_UPDATE_RATE` is 3,
so pictures are shown every 2 video frames instead of 3. On the title
screen and menus it is 1, which gives 0; the patch has the same
behavior there. 6 writes, 12 lines with checks. Original and new words (VRAM from
`oot-ntsc-1.0.map` and the ELF; RAM is where the code writes):

```
code 0x800a1644 -> RAM 0x800a1644: a0400010 sb zero,16(v0) => aca2000c sw v0,12(a1)
code 0x800a1654 -> RAM 0x800a1654: a04d0011 sb t5,17(v0) => 25adffff addiu t5,t5,-1
code 0x800a1658 -> RAM 0x800a1658: aca2000c sw v0,12(a1) => a44d0010 sh t5,16(v0)
```

**US 1.2 evidence:** In 1.2, `Graph_TaskSet00` also stores `xScale` and
`yScale` (`#if OOT_VERSION >= PAL_1_0`), so the code around the store is
in a different order: `sb zero,16(v0)` is at 0x800A1D1C, `lh t5,272(t4)`
at 0x800A1D30, `sb t5,17(v0)` at 0x800A1D34 and `sw v0,12(a1)` at
0x800A1D38. The instructions between them don't change `a1` or `v0`. The
same change as in 1.0 fits. 6 writes, 12 lines with checks. From the
matching 1.2 build (`VERSION=ntsc-1.2 REGION=US`):

```
code 0x800a1d1c -> RAM 0x800a1d1c: a0400010 sb zero,16(v0) => aca2000c sw v0,12(a1)
code 0x800a1d34 -> RAM 0x800a1d34: a04d0011 sb t5,17(v0) => 25adffff addiu t5,t5,-1
code 0x800a1d38 -> RAM 0x800a1d38: aca2000c sw v0,12(a1) => a44d0010 sh t5,16(v0)
```

**Revisions:** US NTSC 1.0 and US 1.2 (Rev 2), each with its own codes.
1.1 not checked.

**Caveats:**

- Not tested.
- Changes instructions in `code`, which is always loaded at the same
  address. Each write has a D1 line that checks the original value
  first. The N64's instruction cache can keep running the old
  instructions for a short time. Emulators with a recompiler (dynarec)
  may not see the change; if the code does nothing, try an interpreter
  core.
- The half-speed and up-to-3x codes change the same instructions. Use
  only one of the three.

## The game runs up to 3 times as fast

**Codes (US 1.0):** `D10A1650 858D` + `810A1650 240D` + `D10A1652 0110` + `810A1652 0001`
**Codes for US 1.2 (Rev 2):** `D10A1D30 858D` + `810A1D30 240D` + `D10A1D32 0110` + `810A1D32 0001`
**Patch version:** see "The game runs up to 3 times as fast" in `oot_patches.md`
**Recorded:** 2026-12-05 02:52:49

**Mechanism:** The patch sets `cfb->updateRate` to 1 in `Graph_TaskSet00`. This
code changes `lh t5,272(t4)` (the load of `R_UPDATE_RATE`) to
`li t5,1`, so the next `sb t5,17(v0)` stores 1.

**Evidence:** `Graph_TaskSet00` in `code` (map). `R_UPDATE_RATE` itself is not
changed, the same as the patch. 2 writes, 4 lines with checks. Original and new words (VRAM from
`oot-ntsc-1.0.map` and the ELF; RAM is where the code writes):

```
code 0x800a1650 -> RAM 0x800a1650: 858d0110 lh t5,272(t4) => 240d0001 li t5,1
```

**US 1.2 evidence:** In 1.2, `Graph_TaskSet00` also stores `xScale` and
`yScale` (`#if OOT_VERSION >= PAL_1_0`), so the code around the store is
in a different order: `sb zero,16(v0)` is at 0x800A1D1C, `lh t5,272(t4)`
at 0x800A1D30, `sb t5,17(v0)` at 0x800A1D34 and `sw v0,12(a1)` at
0x800A1D38. The instructions between them don't change `a1` or `v0`. 2
writes, 4 lines with checks. From the matching 1.2 build
(`VERSION=ntsc-1.2 REGION=US`):

```
code 0x800a1d30 -> RAM 0x800a1d30: 858d0110 lh t5,272(t4) => 240d0001 li t5,1
```

**Revisions:** US NTSC 1.0 and US 1.2 (Rev 2), each with its own codes.
1.1 not checked.

**Caveats:**

- Not tested.
- Changes instructions in `code`, which is always loaded at the same
  address. Each write has a D1 line that checks the original value
  first. The N64's instruction cache can keep running the old
  instructions for a short time. Emulators with a recompiler (dynarec)
  may not see the change; if the code does nothing, try an interpreter
  core.
- The half-speed and 1.5x codes change nearby instructions. Use only one
  of the three.

## A new game starts with the debug save

**Codes (US 1.0):** `D1090C3A 3FF0` + `81090C3A 403B` + `D1090C5A FFF1` + `81090C5A 0000`
**Codes for US 1.2 (Rev 2):** `D109127A 4184` + `8109127A 41CF` + `D109129A FFF1` + `8109129A 0000`
**Patch version:** see "A new game starts with the debug save" in `oot_patches.md`
**Recorded:** 2026-12-05 02:52:49

**Mechanism:** `Sram_InitSave` (`src/code/z_sram.c`) calls `Sram_InitNewSave()`
and then sets `gSaveContext.save.cutsceneIndex = CS_INDEX_1` (0xFFF1).
This code changes the `jal Sram_InitNewSave` (0x8008FFC0) to
`jal Sram_InitDebugSave` (0x800900EC), and the `li t9,0xfff1` to
`li t9,0`, the same as the patch.

**Evidence:** `Sram_InitSave`, `Sram_InitNewSave` and `Sram_InitDebugSave` are in
`code` (map). Only the low halfword of the `jal` changes. 2 writes, 4 lines with checks. Original and new words (VRAM from
`oot-ntsc-1.0.map` and the ELF; RAM is where the code writes):

```
code 0x80090c38 -> RAM 0x80090c38: 0c023ff0 jal 0x8008ffc0 => 0c02403b jal 0x800900ec
code 0x80090c58 -> RAM 0x80090c58: 3419fff1 li t9,0xfff1 => 34190000 li t9,0x0
```

**US 1.2 evidence:** The function's instructions are the same as in 1.0
apart from addresses and call targets (both builds' ELF files compared),
and each original word matches. In 1.2 `Sram_InitNewSave` is 0x80090610
and `Sram_InitDebugSave` is 0x8009073C (map). 2 writes, 4 lines with
checks. From the matching 1.2 build (`VERSION=ntsc-1.2 REGION=US`):

```
code 0x80091278 -> RAM 0x80091278: 0c024184 jal 0x80090610 => 0c0241cf jal 0x8009073c
code 0x80091298 -> RAM 0x80091298: 3419fff1 li t9,0xfff1 => 34190000 li t9,0x0
```

**Revisions:** US NTSC 1.0 and US 1.2 (Rev 2), each with its own codes.
1.1 not checked.

**Caveats:**

- Not tested.
- Changes instructions in `code`, which is always loaded at the same
  address. Each write has a D1 line that checks the original value
  first. The N64's instruction cache can keep running the old
  instructions for a short time. Emulators with a recompiler (dynarec)
  may not see the change; if the code does nothing, try an interpreter
  core.

## The low health alarm is silent

**Codes (US 1.0):** `D1065A9C 1040` + `81065A9C 1000`
**Codes for US 1.2 (Rev 2):** `D106615C 1040` + `8106615C 1000`
**Patch version:** see "The low health alarm is silent" in `oot_patches.md`
**Recorded:** 2026-12-05 02:52:50

**Mechanism:** In `Health_UpdateBeatingHeart` (`src/code/z_lifemeter.c`) the game plays `NA_SE_SY_HITPOINT_ALARM` when
`Health_IsCritical()` returns true. The patch removes the call. This
code changes the `beqz v0` after `jal Health_IsCritical` to `b`, so the
sound call is always skipped.

**Evidence:** The branch is at 0x80065A9C in `code`, right after the
`Health_IsCritical` call; its target is past the `Sfx_PlaySfxCentered`
call. 1 writes, 2 lines with checks. Original and new words (VRAM from
`oot-ntsc-1.0.map` and the ELF; RAM is where the code writes):

```
code 0x80065a9c -> RAM 0x80065a9c: 10400014 beqz v0,0x80065af0 => 10000014 b 0x80065af0
```

**US 1.2 evidence:** The function's instructions are the same as in 1.0
apart from addresses and call targets (both builds' ELF files compared),
and each original word matches. 1 writes, 2 lines with checks. From the
matching 1.2 build (`VERSION=ntsc-1.2 REGION=US`):

```
code 0x8006615c -> RAM 0x8006615c: 10400014 beqz v0,0x800661b0 => 10000014 b 0x800661b0
```

**Revisions:** US NTSC 1.0 and US 1.2 (Rev 2), each with its own codes.
1.1 not checked.

**Caveats:**

- Not tested.
- Changes instructions in `code`, which is always loaded at the same
  address. Each write has a D1 line that checks the original value
  first. The N64's instruction cache can keep running the old
  instructions for a short time. Emulators with a recompiler (dynarec)
  may not see the change; if the code does nothing, try an interpreter
  core.

## Items are collected anywhere in the room

**Codes (US 1.0):** `D1012C70 1040` + `81012C70 1400` + `D1012E48 0200` + `81012E48 3C07` + `D1012E4A 2025` + `81012E4A 47C3` + `D1012E4E 8B3D` + `81012E4E 8AF5` + `D1012E50 0220` + `81012E50 AFA7` + `D1012E52 2825` + `81012E52 0010`
**Codes for US 1.2 (Rev 2):** `D10132B0 1040` + `810132B0 1400` + `D1013488 0200` + `81013488 3C07` + `D101348A 2025` + `8101348A 47C3` + `D101348E 8CCD` + `8101348E 8C85` + `D1013490 0220` + `81013490 AFA7` + `D1013492 2825` + `81013492 0010`
**Patch version:** see "Items are collected anywhere in the room" in `oot_patches.md`
**Recorded:** 2026-12-05 02:52:50

**Mechanism:** The patch changes two things in `EnItem00_Update`
(`src/code/z_en_item00.c`): the pickup range check (30 across, -50 to
50 up and down) becomes 100000, and `Actor_OfferGetItemNearby` (range
50 / 10) becomes `Actor_OfferGetItem(..., 100000.0f, 100000.0f)`. This
code skips the range check instead of widening it. When an item is out
of range, the game calls `Actor_HasParent` and returns if there is no
parent. The `beqz v0` after that call becomes `bnez zero` (never
taken), so every item goes on as if it were in range. The call is
changed to `jal Actor_OfferGetItem` with `lui a3,0x47C3` (xz range,
about 99840) and `sw a3,16(sp)` (y range).

**Evidence:** The delay slot of the changed branch (`lui t6,0x1`) runs on
both paths, as it did before, and the in-range path branches to the
instruction right after it. The two `move` instructions that set `a0`
and `a1` before the offer call are replaced. `Actor_HasParent`, called
just before, is a leaf function that doesn't change `a0` or `a1`, so
they still hold the actor and play. `EnItem00_Update` doesn't use
16(sp) at that point (it is the argument area). 4 writes, 12 lines with
checks (was 16 lines, with three range constants). Original and new
words (VRAM from `oot-ntsc-1.0.map` and the ELF; RAM is where the code
writes):

```
code 0x80012c70 -> RAM 0x80012c70: 104000cc beqz v0,0x80012fa4 => 140000cc bnez zero,0x80012fa4
code 0x80012e48 -> RAM 0x80012e48: 02002025 move a0,s0 => 3c0747c3 lui a3,0x47c3
code 0x80012e4c -> RAM 0x80012e4c: 0c008b3d jal 0x80022cf4 => 0c008af5 jal 0x80022bd4
code 0x80012e50 -> RAM 0x80012e50: 02202825 move a1,s1 => afa70010 sw a3,16(sp)
```

**US 1.2 evidence:** The function's instructions are the same as in 1.0
apart from addresses and call targets (both builds' ELF files compared),
and each original word matches. In 1.2 `Actor_OfferGetItemNearby` is
0x80023334 and `Actor_OfferGetItem` is 0x80023214 (map). 6 writes, 12
lines with checks. From the matching 1.2 build (`VERSION=ntsc-1.2
REGION=US`):

```
code 0x800132b0 -> RAM 0x800132b0: 104000cc beqz v0,0x800135e4 => 140000cc bnez zero,0x800135e4
code 0x80013488 -> RAM 0x80013488: 02002025 move a0,s0 => 3c0747c3 lui a3,0x47c3
code 0x8001348c -> RAM 0x8001348c: 0c008ccd jal 0x80023334 => 0c008c85 jal 0x80023214
code 0x80013490 -> RAM 0x80013490: 02202825 move a1,s1 => afa70010 sw a3,16(sp)
```

**Revisions:** US NTSC 1.0 and US 1.2 (Rev 2), each with its own codes.
1.1 not checked.

**Caveats:**

- Not tested.
- Changes instructions in `code`, which is always loaded at the same
  address. Each write has a D1 line that checks the original value
  first. The N64's instruction cache can keep running the old
  instructions for a short time. Emulators with a recompiler (dynarec)
  may not see the change; if the code does nothing, try an interpreter
  core.

## Music and sound effects play 2 whole tones higher

**Codes (US 1.0):** `D1127E90 3F80` + `81127E90 3FA1`
**Codes for US 1.2 (Rev 2):** `D1128760 3F80` + `81128760 3FA1`
**Patch version:** see "Music and sound effects play 2 whole tones higher" in `oot_patches.md`
**Recorded:** 2026-12-05 02:52:50

**Mechanism:** The patch multiplies each note's frequency by 1.2599 in
`Audio_ProcessNotes` (`src/audio/internal/playback.c`), right after
`sampleStateAttrs.frequency *= gAudioCtx.audioBufferParameters.resampleRate;`.
`resampleRate` is a variable in `gAudioCtx`, only set once
(`32000.0f / samplingFrequency`, which is 1.0) in
`src/audio/internal/heap.c`, and only read here. This code writes the
upper halfword of `resampleRate` as 0x3FA1, which makes it 1.2578125
(3.97 semitones up).

**Evidence:** `gAudioCtx` is 0x80125630 (map). `audioBufferParameters` is at
0x2848 and `resampleRate` at 0x18 in it (`include/audio.h`), so the
address is 0x80127E90. Read in RAM (save state): 0x3F800000 (1.0). 1 write, 2 lines with checks. Original and new words (VRAM from
`oot-ntsc-1.0.map` and the ELF; RAM is where the code writes):

```
data RAM 0x80127e90 (gAudioCtx 0x80125630 + 0x2848 + 0x18, audioBufferParameters.resampleRate): 0x3F800000 (1.0) => 0x3FA10000 (1.2578125)
```

**US 1.2 evidence:** `gAudioCtx` is 0x80125F00 in the 1.2 map, and the
struct offsets are the same. Read in RAM (save state): 0x3F800000 (1.0).
1 write, 2 lines with checks. From the matching 1.2 build
(`VERSION=ntsc-1.2 REGION=US`):

```
data RAM 0x80128760 (gAudioCtx 0x80125F00 + 0x2848 + 0x18, audioBufferParameters.resampleRate): 0x3F800000 (1.0) => 0x3FA10000 (1.2578125)
```

**Revisions:** US NTSC 1.0 and US 1.2 (Rev 2), each with its own codes.
1.1 not checked.

**Caveats:**

- Not tested.
- The D1 check only writes while the value is still 1.0. Once the code
  has written it, the check fails and nothing more is written. The check
  also keeps the code from writing on other ROM versions, where this
  address may hold something else.
- The GameShark writes it again after the audio heap resets it.

## The sword hits enemies across most of the screen

**Codes (US 1.0):** `D107B4FE 4496` + `8107B4FE 46EA`
**Codes for US 1.2 (Rev 2):** `D107BB8E 4496` + `8107BB8E 46EA`
**Patch version:** see "The sword hits enemies across most of the screen" in `oot_patches.md`
**Recorded:** 2026-12-05 02:52:50

**Mechanism:** `Player_CalcMeleeWeaponTipPositions` (`src/code/z_player_lib.c`,
in `code`) does `sMeleeWeaponTipOffsetFromLeftHand1.x += 1200.0f;`. The
patch makes it 30000.0f. This code changes `lui at,0x4496` (1200.0f) to
`lui at,0x46EA` (29952.0f).

**Evidence:** `Player_CalcMeleeWeaponTipPositions` is in `code` (map), so this is a
fixed address, not the player overlay. 1 writes, 2 lines with checks. Original and new words (VRAM from
`oot-ntsc-1.0.map` and the ELF; RAM is where the code writes):

```
code 0x8007b4fc -> RAM 0x8007b4fc: 3c014496 lui at,0x4496 => 3c0146ea lui at,0x46ea
```

**US 1.2 evidence:** The function's instructions are the same as in 1.0
apart from addresses and call targets (both builds' ELF files compared),
and each original word matches. 1 writes, 2 lines with checks. From the
matching 1.2 build (`VERSION=ntsc-1.2 REGION=US`):

```
code 0x8007bb8c -> RAM 0x8007bb8c: 3c014496 lui at,0x4496 => 3c0146ea lui at,0x46ea
```

**Revisions:** US NTSC 1.0 and US 1.2 (Rev 2), each with its own codes.
1.1 not checked.

**Caveats:**

- Not tested.
- Changes instructions in `code`, which is always loaded at the same
  address. Each write has a D1 line that checks the original value
  first. The N64's instruction cache can keep running the old
  instructions for a short time. Emulators with a recompiler (dynarec)
  may not see the change; if the code does nothing, try an interpreter
  core.

## Frame advance on controller 1 (L pauses, R steps one frame)

**Codes (US 1.0):** `D1079166 0000` + `81079166 000C` + `D107916A 0010` + `8107916A 0020` + `D107916C 546F` + `8107916C 51E0` + `D107917C 3319` + `8107917C 3039` + `D10791A8 3049` + `810791A8 3029` + `D109AF52 002C` + `8109AF52 0014`
**Codes for US 1.2 (Rev 2):** `D10797F6 0000` + `810797F6 000C` + `D10797FA 0010` + `810797FA 0020` + `D10797FC 546F` + `810797FC 51E0` + `D107980C 3319` + `8107980C 3039` + `D1079838 3049` + `81079838 3029` + `D109B642 002C` + `8109B642 0014`
**Patch version:** see "Frame advance on controller 1 (L pauses, R steps one frame)" in `oot_patches.md`
**Recorded:** 2026-12-05 02:52:50

**Mechanism:** The patch changes `FrameAdvance_Update` (`src/code/z_frame_advance.c`)
to toggle on a press of L (was R + D-down) and to step with R alone
(was Z + R), and makes `Play_Update` pass `input[0]` (was `input[1]`)
when not paused. This code:

- reads `press` (offset 12) instead of `cur` with mask 0x20 (L), and
  changes `bnel v1,t7` to `beqzl t7`;
- turns the D-down test into one that always passes
  (`andi t9,at,0x400`, where `at` is 0x400);
- turns the Z test into one that always passes
  (`andi t1,at,0x2000`, where `at` is 0x2000);
- changes `addiu a1,s0,44` (`&input[1]`) in `Play_Update` to
  `addiu a1,s0,20` (`&input[0]`).

**Evidence:** `FrameAdvance_Update` and `Play_Update` are in `code` (map).
`Input` is 0x18 bytes, `input` is at 0x14 in `GameState`, `cur.button`
at 0 and `press.button` at 0xC. `BTN_L` is 0x0020, `BTN_R` 0x0010. 6 writes, 12 lines with checks. Original and new words (VRAM from
`oot-ntsc-1.0.map` and the ELF; RAM is where the code writes):

```
code 0x80079164 -> RAM 0x80079164: 94ae0000 lhu t6,0(a1) => 94ae000c lhu t6,12(a1)
code 0x80079168 -> RAM 0x80079168: 31cf0010 andi t7,t6,0x10 => 31cf0020 andi t7,t6,0x20
code 0x8007916c -> RAM 0x8007916c: 546f000a bnel v1,t7,0x80079198 => 51e0000a beqzl t7,0x80079198
code 0x8007917c -> RAM 0x8007917c: 33190400 andi t9,t8,0x400 => 30390400 andi t9,at,0x400
code 0x800791a8 -> RAM 0x800791a8: 30492000 andi t1,v0,0x2000 => 30292000 andi t1,at,0x2000
code 0x8009af50 -> RAM 0x8009af50: 2605002c addiu a1,s0,44 => 26050014 addiu a1,s0,20
```

**US 1.2 evidence:** The function's instructions are the same as in 1.0
apart from addresses and call targets (both builds' ELF files compared),
and each original word matches. 6 writes, 12 lines with checks. From the
matching 1.2 build (`VERSION=ntsc-1.2 REGION=US`):

```
code 0x800797f4 -> RAM 0x800797f4: 94ae0000 lhu t6,0(a1) => 94ae000c lhu t6,12(a1)
code 0x800797f8 -> RAM 0x800797f8: 31cf0010 andi t7,t6,0x10 => 31cf0020 andi t7,t6,0x20
code 0x800797fc -> RAM 0x800797fc: 546f000a bnel v1,t7,0x80079828 => 51e0000a beqzl t7,0x80079828
code 0x8007980c -> RAM 0x8007980c: 33190400 andi t9,t8,0x400 => 30390400 andi t9,at,0x400
code 0x80079838 -> RAM 0x80079838: 30492000 andi t1,v0,0x2000 => 30292000 andi t1,at,0x2000
code 0x8009b640 -> RAM 0x8009b640: 2605002c addiu a1,s0,44 => 26050014 addiu a1,s0,20
```

**Revisions:** US NTSC 1.0 and US 1.2 (Rev 2), each with its own codes.
1.1 not checked.

**Caveats:**

- Not tested.
- Changes instructions in `code`, which is always loaded at the same
  address. Each write has a D1 line that checks the original value
  first. The N64's instruction cache can keep running the old
  instructions for a short time. Emulators with a recompiler (dynarec)
  may not see the change; if the code does nothing, try an interpreter
  core.
- Unlike the patch, controller 1 is also used while the game is paused
  (the patch switches to controller 2 there). In the pause menu, L turns
  frame advance on, and then the menu only moves with R. Press L again
  to turn it off.
- L also turns the minimap on and off, as before.

## The spin attack charges at once

**Codes (US 1.0):** `D138DFD4 4480` + `8138DFD4 3C01` + `D138DFD6 2000` + `8138DFD6 3F80` + `D138DFDA 0004` + `8138DFDA 0001`
**Codes for US 1.2 (Rev 2):** `D138E790 4480` + `8138E790 3C01` + `D138E792 2000` + `8138E792 3F80` + `D138E796 0004` + `8138E796 0001`
**Patch version:** see "The spin attack charges at once" in `oot_patches.md`
**Recorded:** 2026-12-05 02:52:50

**Mechanism:** `func_80837530` (`ovl_player_actor/z_player.c`) sets
`this->unk_858 = 0.0f` (the charge) when a spin attack starts charging.
The patch sets 1.0f. In the compiled code that path is
`mtc1 zero,f4` / `b` / `swc1 f4,2120(s0)`. This code changes it to
`lui at,0x3F80` and moves the branch to the other path's
`mtc1 at,f6` / `swc1 f6,2120(s0)`, so 1.0f is stored.

**Evidence:** `unk_858` is at 0x848 (2120) in `Player`. 3 writes, 6 lines with checks. Original and new words (VRAM from
`oot-ntsc-1.0.map` and the ELF; RAM is where the code writes):

```
player 0x80835634 -> RAM 0x8038dfd4: 44802000 mtc1 zero,$f4 => 3c013f80 lui at,0x3f80
player 0x80835638 -> RAM 0x8038dfd8: 10000004 b 0x8083564c => 10000001 b 0x80835640
```

**US 1.2 evidence:** The function's instructions are the same as in 1.0
apart from addresses and call targets (both builds' ELF files compared),
and each original word matches. 3 writes, 6 lines with checks. From the
matching 1.2 build (`VERSION=ntsc-1.2 REGION=US`):

```
player 0x80835640 -> RAM 0x8038e790: 44802000 mtc1 zero,$f4 => 3c013f80 lui at,0x3f80
player 0x80835644 -> RAM 0x8038e794: 10000004 b 0x80835658 => 10000001 b 0x8083564c
```

**Revisions:** US NTSC 1.0 and US 1.2 (Rev 2), each with its own codes.
1.1 not checked.

**Caveats:**

- Not tested.
- Changes instructions in the player overlay (`ovl_player_actor`). It
  only works while that overlay is loaded at 0x80388B60 (the
  `sKaleidoAreaPtr` buffer, set by `Play_Init`; measured on 2026-12-05
  in the title demo and in Link's house, the same both times). The pause
  menu uses the same RAM. The D1 checks stop the code from writing into
  it, and the code applies again when the player overlay comes back.
  Some of the original words are relocated at load time, so the D1
  values were read from RAM in a save state, not from the ROM. The N64's
  instruction cache and emulator recompilers can delay or hide the
  change.
- In US 1.2 the player overlay loads at 0x80389310. This was measured
  only in the title demo on 2026-12-05 (in 1.0 the title demo and
  Link's house gave the same address).

## Link's house door leads to the Chamber of the Sages

**Codes (US 1.0):** `D11DA2BA 0211` + `811DA2BA 006B`
**Codes for US 1.2 (Rev 2):** `D11DAB7A 0211` + `811DAB7A 006B`
**Patch version:** see "Link's house door leads to the Chamber of the Sages" in `oot_patches.md`
**Recorded:** 2026-12-05 02:52:50

**Mechanism:** The patch sets `play->nextEntranceIndex = ENTR_CHAMBER_OF_THE_SAGES_0`
(0x06B) when Link takes an exit in Link's house. The only exit there
leads to `ENTR_KOKIRI_FOREST_3` (0x211), and no other scene or code uses
that entrance. This code watches `nextEntranceIndex` and changes 0x211
to 0x06B. It is set when Link walks into the door and read when the fade
out ends, so the GameShark has several frames to change it.

**Evidence:** The PlayState was found in RAM (save state in Link's house) by its
`main` pointer (`Play_Main`, 0x8009CAC8): it is at 0x801C84A0. Its
`sceneId` (0xA4) reads 0x0034 (`SCENE_LINKS_HOUSE`).
`nextEntranceIndex` is at 0x11E1A (`include/play_state.h`), so the
address is 0x801DA2BA. Link's house exit lists are in
`extracted/ntsc-1.0/assets/scenes/indoors/link_home/`. 1 write, 2 lines. Original and new words (VRAM from
`oot-ntsc-1.0.map` and the ELF; RAM is where the code writes):

```
data RAM 0x801da2ba (PlayState 0x801c84a0 + 0x11E1A, nextEntranceIndex): 0x0211 (ENTR_KOKIRI_FOREST_3) => 0x006B (ENTR_CHAMBER_OF_THE_SAGES_0)
```

**US 1.2 evidence:** The game's `PlayState` is at 0x801C8D60 in 1.2
(found in RAM by `Play_Main` 0x8009D1B8 at +4, in the title demo, scene
0x51). `nextEntranceIndex` is at +0x11E1A, as in 1.0, and the entrance
numbers are the same. 1 write, 2 lines. From the matching 1.2 build
(`VERSION=ntsc-1.2 REGION=US`):

```
data RAM 0x801dab7a (PlayState 0x801c8d60 + 0x11E1A, nextEntranceIndex): 0x0211 (ENTR_KOKIRI_FOREST_3) => 0x006B (ENTR_CHAMBER_OF_THE_SAGES_0)
```

**Revisions:** US NTSC 1.0 and US 1.2 (Rev 2), each with its own codes.
1.1 not checked.

**Caveats:**

- Not tested.
- The PlayState address was measured once. It comes from the same
  allocation that put the player overlay at the same address in the
  title demo and in Link's house, so it should not move, but if the code
  does nothing, this is the first thing to check.
- Like the patch, the Chamber of the Sages may play a cutscene or have
  no exit, depending on the story.
- In US 1.2 the `PlayState` address was measured only in the title
  demo.

## Every arrow is a fire arrow

**Codes (US 1.0):** `D138AEFE 000B` + `8138AEFE 0009` + `D138AF26 0002` + `8138AF26 0003`
**Codes for US 1.2 (Rev 2):** `D138B6BE 000B` + `8138B6BE 0009` + `D138B6E6 0002` + `8138B6E6 0003`
**Patch version:** see "Every arrow is a fire arrow" in `oot_patches.md`
**Recorded:** 2026-12-05 02:52:50

**Mechanism:** In `func_8083442C` (`ovl_player_actor/z_player.c`), a magic
arrow (type 3 to 5) asks for magic, and if there isn't enough it becomes
`ARROW_NORMAL` (`li t2,2` / `sw t2,80(sp)`). The patch then turns
`ARROW_NORMAL` and `ARROW_NORMAL_HORSE` into `ARROW_FIRE`. This code
sends the plain and horse arrows (type below 3) to that same
`sw t2,80(sp)`, and changes the `li t2,2` to `li t2,3`. The result is
the same as the patch: plain arrows become fire arrows with no magic
cost, and a magic arrow without enough magic becomes a fire arrow.

**Evidence:** `arrowType` is at 80(sp). The `bltz v0` (type - 3 < 0) at
0x8083255C now targets 0x80832584 (the `li t2` in the delay slot of the
`Magic_RequestChange` result branch). Deku seeds (type 9) are not
changed. 2 writes, 4 lines with checks. Original and new words (VRAM from
`oot-ntsc-1.0.map` and the ELF; RAM is where the code writes):

```
player 0x8083255c -> RAM 0x8038aefc: 0440000b bltz v0,0x8083258c => 04400009 bltz v0,0x80832584
player 0x80832584 -> RAM 0x8038af24: 240a0002 li t2,2 => 240a0003 li t2,3
```

**US 1.2 evidence:** The function's instructions are the same as in 1.0
apart from addresses and call targets (both builds' ELF files compared),
and each original word matches. 2 writes, 4 lines with checks. From the
matching 1.2 build (`VERSION=ntsc-1.2 REGION=US`):

```
player 0x8083256c -> RAM 0x8038b6bc: 0440000b bltz v0,0x8083259c => 04400009 bltz v0,0x80832594
player 0x80832594 -> RAM 0x8038b6e4: 240a0002 li t2,2 => 240a0003 li t2,3
```

**Revisions:** US NTSC 1.0 and US 1.2 (Rev 2), each with its own codes.
1.1 not checked.

**Caveats:**

- Not tested.
- Changes instructions in the player overlay (`ovl_player_actor`). It
  only works while that overlay is loaded at 0x80388B60 (the
  `sKaleidoAreaPtr` buffer, set by `Play_Init`; measured on 2026-12-05
  in the title demo and in Link's house, the same both times). The pause
  menu uses the same RAM. The D1 checks stop the code from writing into
  it, and the code applies again when the player overlay comes back.
  Some of the original words are relocated at load time, so the D1
  values were read from RAM in a save state, not from the ROM. The N64's
  instruction cache and emulator recompilers can delay or hide the
  change.
- Changes the same instructions as "Every arrow is an ice arrow". Use
  only one.
- In US 1.2 the player overlay loads at 0x80389310. This was measured
  only in the title demo on 2026-12-05 (in 1.0 the title demo and
  Link's house gave the same address).

## Every arrow is an ice arrow

**Codes (US 1.0):** `D138AEFE 000B` + `8138AEFE 0009` + `D138AF26 0002` + `8138AF26 0004`
**Codes for US 1.2 (Rev 2):** `D138B6BE 000B` + `8138B6BE 0009` + `D138B6E6 0002` + `8138B6E6 0004`
**Patch version:** see "Every arrow is an ice arrow" in `oot_patches.md`
**Recorded:** 2026-12-05 02:52:50

**Mechanism:** The same as "Every arrow is a fire arrow", with `li t2,4`
(`ARROW_ICE`).

**Evidence:** See "Every arrow is a fire arrow". 2 writes, 4 lines with checks. Original and new words (VRAM from
`oot-ntsc-1.0.map` and the ELF; RAM is where the code writes):

```
player 0x8083255c -> RAM 0x8038aefc: 0440000b bltz v0,0x8083258c => 04400009 bltz v0,0x80832584
player 0x80832584 -> RAM 0x8038af24: 240a0002 li t2,2 => 240a0004 li t2,4
```

**US 1.2 evidence:** The function's instructions are the same as in 1.0
apart from addresses and call targets (both builds' ELF files compared),
and each original word matches. 2 writes, 4 lines with checks. From the
matching 1.2 build (`VERSION=ntsc-1.2 REGION=US`):

```
player 0x8083256c -> RAM 0x8038b6bc: 0440000b bltz v0,0x8083259c => 04400009 bltz v0,0x80832594
player 0x80832594 -> RAM 0x8038b6e4: 240a0002 li t2,2 => 240a0004 li t2,4
```

**Revisions:** US NTSC 1.0 and US 1.2 (Rev 2), each with its own codes.
1.1 not checked.

**Caveats:**

- Not tested.
- Changes instructions in the player overlay (`ovl_player_actor`). It
  only works while that overlay is loaded at 0x80388B60 (the
  `sKaleidoAreaPtr` buffer, set by `Play_Init`; measured on 2026-12-05
  in the title demo and in Link's house, the same both times). The pause
  menu uses the same RAM. The D1 checks stop the code from writing into
  it, and the code applies again when the player overlay comes back.
  Some of the original words are relocated at load time, so the D1
  values were read from RAM in a save state, not from the ROM. The N64's
  instruction cache and emulator recompilers can delay or hide the
  change.
- Changes the same instructions as "Every arrow is a fire arrow". Use
  only one.
- In US 1.2 the player overlay loads at 0x80389310. This was measured
  only in the title demo on 2026-12-05 (in 1.0 the title demo and
  Link's house gave the same address).

## Link walks through walls

**Codes (US 1.0):** `D139E6CA 0026` + `8139E6CA 001F` + `D139E71E 0039` + `8139E71E 0038` + `D139E74E 003C` + `8139E74E 003E` + `D139E75E 0002` + `8139E75E FFFA`
**Codes for US 1.2 (Rev 2):** `D139EEFE 0026` + `8139EEFE 001F` + `D139EF52 0039` + `8139EF52 0038` + `D139EF82 003C` + `8139EF82 003E` + `D139EF92 0002` + `8139EF92 FFFA`
**Patch version:** see "Link walks through walls" in `oot_patches.md`
**Recorded:** 2026-12-05 02:52:50

**Mechanism:** `Player_ProcessSceneCollision` (`ovl_player_actor/z_player.c`)
calls `Actor_UpdateBgCheckInfo` with `flags`. The patch clears
`UPDBGCHECKINFO_FLAG_0` (the wall check) and `BGCHECKFLAG_WALL` first.
This code sends the two common paths to code that is already there:
the door-action path, which clears `BGCHECKFLAG_WALL` and
`BGCHECKFLAG_PLAYER_WALL_INTERACT` and sets `flags`.

- The normal path (`stateFlags1` has neither bit 29 nor 31) and the
  last `else` (`b` to the end) now branch to that code.
- Its `li v0,60` becomes `li v0,62` (every flag except the wall check).
- `li v0,57` (the falling-while-loading path) becomes 56.

**Evidence:** `bgCheckFlags` is at 0x088 in `Actor`. The other constant (56)
doesn't include flag 0. The delay slot of the `b` is `li v0,63`, which
the target overwrites with 62. The delay slot of the `beqz` is
`sll t0,v0,0`, which the target doesn't read. 4 writes, 8 lines with
checks (was 18 lines). Original and new words (VRAM from
`oot-ntsc-1.0.map` and the ELF; RAM is where the code writes):

```
player 0x80845d28 -> RAM 0x8039e6c8: 13200026 beqz t9,0x80845dc4 => 1320001f beqz t9,0x80845da8
player 0x80845d7c -> RAM 0x8039e71c: 24020039 li v0,57 => 24020038 li v0,56
player 0x80845dac -> RAM 0x8039e74c: 2402003c li v0,60 => 2402003e li v0,62
player 0x80845dbc -> RAM 0x8039e75c: 10000002 b 0x80845dc8 => 1000fffa b 0x80845da8
```

**US 1.2 evidence:** The function's instructions are the same as in 1.0
apart from addresses and call targets (both builds' ELF files compared),
and each original word matches. 4 writes, 8 lines with checks. From the
matching 1.2 build (`VERSION=ntsc-1.2 REGION=US`):

```
player 0x80845dac -> RAM 0x8039eefc: 13200026 beqz t9,0x80845e48 => 1320001f beqz t9,0x80845e2c
player 0x80845e00 -> RAM 0x8039ef50: 24020039 li v0,57 => 24020038 li v0,56
player 0x80845e30 -> RAM 0x8039ef80: 2402003c li v0,60 => 2402003e li v0,62
player 0x80845e40 -> RAM 0x8039ef90: 10000002 b 0x80845e4c => 1000fffa b 0x80845e2c
```

**Revisions:** US NTSC 1.0 and US 1.2 (Rev 2), each with its own codes.
1.1 not checked.

**Caveats:**

- Not tested.
- Changes instructions in the player overlay (`ovl_player_actor`). It
  only works while that overlay is loaded at 0x80388B60 (the
  `sKaleidoAreaPtr` buffer, set by `Play_Init`; measured on 2026-12-05
  in the title demo and in Link's house, the same both times). The pause
  menu uses the same RAM. The D1 checks stop the code from writing into
  it, and the code applies again when the player overlay comes back.
  Some of the original words are relocated at load time, so the D1
  values were read from RAM in a save state, not from the ROM. The N64's
  instruction cache and emulator recompilers can delay or hide the
  change.
- Unlike the patch, this also clears `BGCHECKFLAG_PLAYER_WALL_INTERACT`
  every frame. The player code only sets that bit when
  `BGCHECKFLAG_WALL` is set, so nothing changes.
- Unlike the patch, the ceiling is also checked while Link walks
  through a door (`Player_Action_80845EF8`) and in
  `Player_Action_80845CA4`. Before, those two actions skipped it.
- In US 1.2 the player overlay loads at 0x80389310. This was measured
  only in the title demo on 2026-12-05 (in 1.0 the title demo and
  Link's house gave the same address).

## All floors are slippery like ice

**Codes (US 1.0):** `D139FE48 5521` + `8139FE48 5529`
**Codes for US 1.2 (Rev 2):** `D13A067C 5521` + `813A067C 5529`
**Patch version:** see "All floors are slippery like ice" in `oot_patches.md`
**Recorded:** 2026-12-05 02:52:50

**Mechanism:** `Player_UpdateCommon` (`ovl_player_actor/z_player.c`) checks
`sFloorType == FLOOR_TYPE_5` (`li at,5` / `bnel t1,at`). The patch
makes the check always true. This code changes `bnel t1,at` to
`bnel t1,t1`, which never branches.

**Evidence:** The load of `sFloorType` (relocated) is not changed. 1 writes, 2 lines with checks. Original and new words (VRAM from
`oot-ntsc-1.0.map` and the ELF; RAM is where the code writes):

```
player 0x808474a8 -> RAM 0x8039fe48: 55210006 bnel t1,at,0x808474c4 => 55290006 bnel t1,t1,0x808474c4
```

**US 1.2 evidence:** The function's instructions are the same as in 1.0
apart from addresses and call targets (both builds' ELF files compared),
and each original word matches. 1 writes, 2 lines with checks. From the
matching 1.2 build (`VERSION=ntsc-1.2 REGION=US`):

```
player 0x8084752c -> RAM 0x803a067c: 55210006 bnel t1,at,0x80847548 => 55290006 bnel t1,t1,0x80847548
```

**Revisions:** US NTSC 1.0 and US 1.2 (Rev 2), each with its own codes.
1.1 not checked.

**Caveats:**

- Not tested.
- Changes instructions in the player overlay (`ovl_player_actor`). It
  only works while that overlay is loaded at 0x80388B60 (the
  `sKaleidoAreaPtr` buffer, set by `Play_Init`; measured on 2026-12-05
  in the title demo and in Link's house, the same both times). The pause
  menu uses the same RAM. The D1 checks stop the code from writing into
  it, and the code applies again when the player overlay comes back.
  Some of the original words are relocated at load time, so the D1
  values were read from RAM in a save state, not from the ROM. The N64's
  instruction cache and emulator recompilers can delay or hide the
  change.
- In US 1.2 the player overlay loads at 0x80389310. This was measured
  only in the title demo on 2026-12-05 (in 1.0 the title demo and
  Link's house gave the same address).

## Adult Link rides his horse backwards

**Codes (US 1.0):** `D13A3A44 51A0` + `813A3A44 11A0` + `D13A3A46 0003` + `813A3A46 0002` + `D13A3A50 8FA7` + `813A3A50 84E2` + `D13A3A52 004C` + `813A3A52 00B6` + `D13A3A94 84E2` + `813A3A94 384F` + `D13A3A96 00B6` + `813A3A96 8000` + `D13A3A98 A602` + `813A3A98 A60F`
**Codes for US 1.2 (Rev 2):** `D13A4278 51A0` + `813A4278 11A0` + `D13A427A 0003` + `813A427A 0002` + `D13A4284 8FA7` + `813A4284 84E2` + `D13A4286 004C` + `813A4286 00B6` + `D13A42C8 84E2` + `813A42C8 384F` + `D13A42CA 00B6` + `813A42CA 8000` + `D13A42CC A602` + `813A42CC A60F`
**Patch version:** see "Adult Link rides his horse backwards" in `oot_patches.md`
**Recorded:** 2026-12-05 02:52:50

**Mechanism:** `Player_Action_8084CC98` (`ovl_player_actor/z_player.c`) does
`this->yaw = this->actor.shape.rot.y = rideActor->actor.shape.rot.y;`.
The patch adds 0x8000 to `shape.rot.y` only. This code needs one more
instruction, so it frees one: the `beqzl t5` / `lw a3,76(sp)` /
`sb zero,2111(s0)` / `lw a3,76(sp)` block becomes a plain `beqz` with
one `lw a3,76(sp)` in its delay slot, and the freed word loads
`lh v0,182(a3)` early. Then `xori t7,v0,0x8000` / `sh t7,182(s0)`
stores the turned angle, and `this->yaw` still gets `v0`.

**Evidence:** `shape.rot.y` is at 0x0B6 (182) in `Actor` and `yaw` at 0x83C (2092)
in `Player`. `v0` is not used between the early load and the stores.
No branch from outside targets the changed words (the only one was the
`beqzl` itself). 7 writes, 14 lines with checks. Original and new words (VRAM from
`oot-ntsc-1.0.map` and the ELF; RAM is where the code writes):

```
player 0x8084b0a4 -> RAM 0x803a3a44: 51a00003 beqzl t5,0x8084b0b4 => 11a00002 beqz t5,0x8084b0b0
player 0x8084b0b0 -> RAM 0x803a3a50: 8fa7004c lw a3,76(sp) => 84e200b6 lh v0,182(a3)
player 0x8084b0f4 -> RAM 0x803a3a94: 84e200b6 lh v0,182(a3) => 384f8000 xori t7,v0,0x8000
player 0x8084b0f8 -> RAM 0x803a3a98: a60200b6 sh v0,182(s0) => a60f00b6 sh t7,182(s0)
```

**US 1.2 evidence:** The function's instructions are the same as in 1.0
apart from addresses and call targets (both builds' ELF files compared),
and each original word matches. 7 writes, 14 lines with checks. From the
matching 1.2 build (`VERSION=ntsc-1.2 REGION=US`):

```
player 0x8084b128 -> RAM 0x803a4278: 51a00003 beqzl t5,0x8084b138 => 11a00002 beqz t5,0x8084b134
player 0x8084b134 -> RAM 0x803a4284: 8fa7004c lw a3,76(sp) => 84e200b6 lh v0,182(a3)
player 0x8084b178 -> RAM 0x803a42c8: 84e200b6 lh v0,182(a3) => 384f8000 xori t7,v0,0x8000
player 0x8084b17c -> RAM 0x803a42cc: a60200b6 sh v0,182(s0) => a60f00b6 sh t7,182(s0)
```

**Revisions:** US NTSC 1.0 and US 1.2 (Rev 2), each with its own codes.
1.1 not checked.

**Caveats:**

- Not tested.
- Changes instructions in the player overlay (`ovl_player_actor`). It
  only works while that overlay is loaded at 0x80388B60 (the
  `sKaleidoAreaPtr` buffer, set by `Play_Init`; measured on 2026-12-05
  in the title demo and in Link's house, the same both times). The pause
  menu uses the same RAM. The D1 checks stop the code from writing into
  it, and the code applies again when the player overlay comes back.
  Some of the original words are relocated at load time, so the D1
  values were read from RAM in a save state, not from the ROM. The N64's
  instruction cache and emulator recompilers can delay or hide the
  change.
- In US 1.2 the player overlay loads at 0x80389310. This was measured
  only in the title demo on 2026-12-05 (in 1.0 the title demo and
  Link's house gave the same address).

## Every chest opens with the short kick

**Codes (US 1.0):** `D13952D0 1081` + `813952D0 1000`
**Codes for US 1.2 (Rev 2):** `D1395ABC 1081` + `81395ABC 1000`
**Patch version:** see "Every chest opens with the short kick" in `oot_patches.md`
**Recorded:** 2026-12-05 02:52:51

**Mechanism:** `Player_ActionHandler_2` (`ovl_player_actor/z_player.c`) uses the
long chest-opening animation when the item is not `ITEM_NONE`, `gi >= 0`
and the item can be obtained. The patch makes the test `0 && ...`. This
code changes the first test, `beq a0,at` (itemId == 0xFF), to `b`, so
the kick is always used.

**Evidence:** The branch target 0x8083C9A4 is the `else` part
(`gPlayerAnim_link_normal_box_kick`, `chest->unk_1F4 = -1`). 1 writes, 2 lines with checks. Original and new words (VRAM from
`oot-ntsc-1.0.map` and the ELF; RAM is where the code writes):

```
player 0x8083c930 -> RAM 0x803952d0: 1081001c beq a0,at,0x8083c9a4 => 1000001c b 0x8083c9a4
```

**US 1.2 evidence:** The function's instructions are the same as in 1.0
apart from addresses and call targets (both builds' ELF files compared),
and each original word matches. 1 writes, 2 lines with checks. From the
matching 1.2 build (`VERSION=ntsc-1.2 REGION=US`):

```
player 0x8083c96c -> RAM 0x80395abc: 1081001c beq a0,at,0x8083c9e0 => 1000001c b 0x8083c9e0
```

**Revisions:** US NTSC 1.0 and US 1.2 (Rev 2), each with its own codes.
1.1 not checked.

**Caveats:**

- Not tested.
- Changes instructions in the player overlay (`ovl_player_actor`). It
  only works while that overlay is loaded at 0x80388B60 (the
  `sKaleidoAreaPtr` buffer, set by `Play_Init`; measured on 2026-12-05
  in the title demo and in Link's house, the same both times). The pause
  menu uses the same RAM. The D1 checks stop the code from writing into
  it, and the code applies again when the player overlay comes back.
  Some of the original words are relocated at load time, so the D1
  values were read from RAM in a save state, not from the ROM. The N64's
  instruction cache and emulator recompilers can delay or hide the
  change.
- In US 1.2 the player overlay loads at 0x80389310. This was measured
  only in the title demo on 2026-12-05 (in 1.0 the title demo and
  Link's house gave the same address).
