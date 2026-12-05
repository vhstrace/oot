# The Legend of Zelda: Ocarina of Time (US NTSC 1.0) GameShark codes

GameShark codes only. Patches (BPS, from C source diffs) are in
`oot_patches.md`. Addresses come from `oot-ntsc-1.0.map` and the C
headers. See `.claude/CLAUDE.md` for the rules. Newest entry last.

## Link runs twice as fast

**Codes:** `D1394A8A 42C8` + `81394A8A 4248` + `D139EB8E 42C8` + `8139EB8E 4248` + `D139EBC2 42C8` + `8139EBC2 4248` + `D139EEDE 42C8` + `8139EEDE 4248` + `D13ABAA4 3E0F` + `813ABAA4 3E8F`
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

**Revisions:** US NTSC 1.0 only. Others not checked.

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

## The game runs at half speed

**Codes:** `D10A1644 A040` + `810A1644 ACA2` + `D10A1646 0010` + `810A1646 000C` + `D10A1654 A04D` + `810A1654 000D` + `D10A1656 0011` + `810A1656 6840` + `D10A1658 ACA2` + `810A1658 A44D` + `D10A165A 000C` + `810A165A 0010`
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

**Revisions:** US NTSC 1.0 only. Others not checked.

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

**Codes:** `D10A1644 A040` + `810A1644 ACA2` + `D10A1646 0010` + `810A1646 000C` + `D10A1654 A04D` + `810A1654 25AD` + `D10A1656 0011` + `810A1656 FFFF` + `D10A1658 ACA2` + `810A1658 A44D` + `D10A165A 000C` + `810A165A 0010`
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

**Revisions:** US NTSC 1.0 only. Others not checked.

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

**Codes:** `D10A1650 858D` + `810A1650 240D` + `D10A1652 0110` + `810A1652 0001`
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

**Revisions:** US NTSC 1.0 only. Others not checked.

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

**Codes:** `D1090C3A 3FF0` + `81090C3A 403B` + `D1090C5A FFF1` + `81090C5A 0000`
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

**Revisions:** US NTSC 1.0 only. Others not checked.

**Caveats:**

- Not tested.
- Changes instructions in `code`, which is always loaded at the same
  address. Each write has a D1 line that checks the original value
  first. The N64's instruction cache can keep running the old
  instructions for a short time. Emulators with a recompiler (dynarec)
  may not see the change; if the code does nothing, try an interpreter
  core.

## The low health alarm is silent

**Codes:** `D1065A9C 1040` + `81065A9C 1000`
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

**Revisions:** US NTSC 1.0 only. Others not checked.

**Caveats:**

- Not tested.
- Changes instructions in `code`, which is always loaded at the same
  address. Each write has a D1 line that checks the original value
  first. The N64's instruction cache can keep running the old
  instructions for a short time. Emulators with a recompiler (dynarec)
  may not see the change; if the code does nothing, try an interpreter
  core.
