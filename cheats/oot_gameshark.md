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

## Every enemy dies in one hit

**Codes:** `D1050508 240A` + `81050508 4600` + `D105050A 0001` + `8105050A 340D` + `D105050C 3C01` + `8105050C 440A` + `D105050E 4F00` + `8105050E 8000` + `D1050510 4449` + `81050510 904B` + `D1050512 F800` + `81050512 0002` + `D1050514 44CA` + `81050514 2401` + `D1050516 F800` + `81050516 0005` + `D1050518 0000` + `81050518 1561` + `D105051A 0000` + `8105051A 0006` + `D105051C 4600` + `8105051C 904C` + `D105051E 3424` + `8105051E 00AF` + `D1050520 444A` + `81050520 1140` + `D1050522 F800` + `81050522 0004` + `D1050524 0000` + `81050524 014C` + `D1050526 0000` + `81050526 082A` + `D1050528 314A` + `81050528 5420` + `D105052A 0078` + `8105052A 0002` + `D105052C 5140` + `8105052C 0180` + `D105052E 0013` + `8105052E 5025` + `D1050530 440A` + `81050530 0000` + `D1050532 8000` + `81050532 0000` + `D1050534 4481` + `81050534 A04A` + `D1050536 8000` + `81050536 00B0` + `D1050538 240A` + `81050538 03E0` + `D105053A 0001` + `8105053A 0008` + `D105053C 4610` + `8105053C 0000` + `D105053E 3401` + `8105053E 0000`
**Patch version:** see "Every enemy dies in one hit" in `oot_patches.md`
**Recorded:** 2026-12-05 02:52:50

**Mechanism:** The patch adds a check in `CollisionCheck_ApplyDamage`
(`src/code/z_collision_check.c`): when the hit actor is
`ACTORCAT_ENEMY` and the damage is not 0 but less than its health, the
damage becomes its health. The function has no room for this, so this
code rewrites its last part (from 0x80050508 on). The original
float-to-int code (`cfc1`/`ctc1` rounding mode work, 11 instructions)
becomes one `trunc.w.s`, which frees the space:

```
trunc.w.s f16,f6      ; damage (always positive here)
mfc1  t2,f16
lbu   t3,2(v0)        ; actor->category
li    at,5            ; ACTORCAT_ENEMY
bne   t3,at,store
lbu   t4,175(v0)      ; colChkInfo.health
beqz  t2,store
slt   at,t2,t4
bnezl at,store
move  t2,t4           ; damage = health
nop
store: sb t2,176(v0)  ; colChkInfo.damage
jr    ra
nop
```

**Evidence:** `v0` holds the actor (`col->actor`), and `f6` the new
`colChkInfo.damage` total as a float. Offsets: `category` 0x002
(`include/actor.h`), `colChkInfo.health` 0xAF, `colChkInfo.damage`
0xB0. No branch from outside jumps into the rewritten range (the only
branch in, at 0x800504F0, targets 0x80050504, before it). 28 writes, 56 lines with checks. Original and new words (VRAM from
`oot-ntsc-1.0.map` and the ELF; RAM is where the code writes):

```
code 0x80050508 -> RAM 0x80050508: 240a0001 li t2,1 => 4600340d trunc.w.s $f16,$f6
code 0x8005050c -> RAM 0x8005050c: 3c014f00 lui at,0x4f00 => 440a8000 mfc1 t2,$f16
code 0x80050510 -> RAM 0x80050510: 4449f800 cfc1 t1,c1_fcsr => 904b0002 lbu t3,2(v0)
code 0x80050514 -> RAM 0x80050514: 44caf800 ctc1 t2,c1_fcsr => 24010005 li at,5
code 0x80050518 -> RAM 0x80050518: 00000000 nop => 15610006 bne t3,at,0x80050534
code 0x8005051c -> RAM 0x8005051c: 46003424 cvt.w.s $f16,$f6 => 904c00af lbu t4,175(v0)
code 0x80050520 -> RAM 0x80050520: 444af800 cfc1 t2,c1_fcsr => 11400004 beqz t2,0x80050534
code 0x80050524 -> RAM 0x80050524: 00000000 nop => 014c082a slt at,t2,t4
code 0x80050528 -> RAM 0x80050528: 314a0078 andi t2,t2,0x78 => 54200002 bnezl at,0x80050534
code 0x8005052c -> RAM 0x8005052c: 51400013 beqzl t2,0x8005057c => 01805025 move t2,t4
code 0x80050530 -> RAM 0x80050530: 440a8000 mfc1 t2,$f16 => 00000000 nop
code 0x80050534 -> RAM 0x80050534: 44818000 mtc1 at,$f16 => a04a00b0 sb t2,176(v0)
code 0x80050538 -> RAM 0x80050538: 240a0001 li t2,1 => 03e00008 jr ra
code 0x8005053c -> RAM 0x8005053c: 46103401 sub.s $f16,$f6,$f16 => 00000000 nop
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
- Long: 28 writes, 56 lines.
- `trunc.w.s` drops the fraction. The original rounds with the current
  rounding mode and clamps values over 2^31; neither matters for damage,
  which is a small positive number.

## Items are collected anywhere in the room

**Codes:** `D1012C70 1040` + `81012C70 1400` + `D1012E48 0200` + `81012E48 3C07` + `D1012E4A 2025` + `81012E4A 47C3` + `D1012E4E 8B3D` + `81012E4E 8AF5` + `D1012E50 0220` + `81012E50 AFA7` + `D1012E52 2825` + `81012E52 0010`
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

**Revisions:** US NTSC 1.0 only. Others not checked.

**Caveats:**

- Not tested.
- Changes instructions in `code`, which is always loaded at the same
  address. Each write has a D1 line that checks the original value
  first. The N64's instruction cache can keep running the old
  instructions for a short time. Emulators with a recompiler (dynarec)
  may not see the change; if the code does nothing, try an interpreter
  core.

## No music

**Codes:** `D10BDEA8 8C82` + `810BDEA8 8C99` + `D10BDEB0 C44A` + `810BDEB0 C72A` + `D10BDEB4 8C58` + `810BDEB4 8F38` + `D10BDEC2 0008` + `810BDEC2 0005` + `D10BDEC4 0000` + `810BDEC4 908B` + `D10BDEC6 0000` + `810BDEC6 0003` + `D10BDEC8 908B` + `810BDEC8 316C` + `D10BDECA 0003` + `810BDECA 0020` + `D10BDECC 316C` + `810BDECC 1180` + `D10BDECE 0020` + `810BDECE 0002` + `D10BDED0 1180` + `810BDED0 C730` + `D10BDED2 0004` + `810BDED2 0028` + `D10BDED4 0000` + `810BDED4 4600` + `D10BDED6 0000` + `810BDED6 8002` + `D10BDED8 C450` + `810BDED8 832D` + `D10BDEDA 0028` + `810BDEDA 0007` + `D10BDEDC 4600` + `810BDEDC 39AD` + `D10BDEDE 8002` + `810BDEDE 0002` + `D10BDEE0 0000` + `810BDEE0 55A0` + `D10BDEE2 0000` + `810BDEE2 0001` + `D10BDEE6 0482` + `810BDEE6 0001` + `D10BDEE8 8C82` + `810BDEE8 4600` + `D10BDEEA 0000` + `810BDEEA 0482`
**Patch version:** see "No music" in `oot_patches.md`
**Recorded:** 2026-12-05 02:52:50

**Mechanism:** The patch sets the channel volume to 0 in
`Audio_SequenceChannelProcessSound` (`src/audio/internal/effects.c`)
when the channel's sequence player is not `SEQ_PLAYER_SFX` (2). This
code rewrites the volume part of that function. It keeps the sequence
player pointer in `t9` instead of `v0`, so `v0` still holds the
channel's first word from the start of the function and the reload
`lw v0,0(a0)` is not needed. That gives room for:

```
lb    t5,7(t9)        ; seqPlayer->playerIdx
xori  t5,t5,2
bnezl t5,next
sub.s f0,f0,f0        ; channelVolume = 0 (not the SFX player)
next: mul.s f18,f0,f0 ; appliedVolume = channelVolume^2
```

**Evidence:** `gAudioCtx.seqPlayers` is at 0x80128B60 (`gAudioCtx` 0x80125630 +
0x3530); in RAM (save state) the `playerIdx` byte of player 0 reads 0 and
that of player 2 reads 2, as expected. `playerIdx` is at 0x007 and `appliedFadeVolume` at
0x030 of `SequencePlayer` (`include/audio.h`). The only branches into
the range are the two rewritten ones. A shorter version that writes 0
to each player's `fadeVolumeScale` and `appliedFadeVolume` was not
used: when the game changes a player's volume, the channels recompute
once with the new value, and music could stay on after that. 23 writes, 46 lines with checks. Original and new words (VRAM from
`oot-ntsc-1.0.map` and the ELF; RAM is where the code writes):

```
code 0x800bdea8 -> RAM 0x800bdea8: 8c82004c lw v0,76(a0) => 8c99004c lw t9,76(a0)
code 0x800bdeb0 -> RAM 0x800bdeb0: c44a0030 lwc1 $f10,48(v0) => c72a0030 lwc1 $f10,48(t9)
code 0x800bdeb4 -> RAM 0x800bdeb4: 8c580000 lw t8,0(v0) => 8f380000 lw t8,0(t9)
code 0x800bdeb8 -> RAM 0x800bdeb8: 00185080 sll t2,t8,0x2 => 00185080 sll t2,t8,0x2
code 0x800bdebc -> RAM 0x800bdebc: 460a4002 mul.s $f0,$f8,$f10 => 460a4002 mul.s $f0,$f8,$f10
code 0x800bdec0 -> RAM 0x800bdec0: 05410008 bgez t2,0x800bdee4 => 05410005 bgez t2,0x800bded8
code 0x800bdec4 -> RAM 0x800bdec4: 00000000 nop => 908b0003 lbu t3,3(a0)
code 0x800bdec8 -> RAM 0x800bdec8: 908b0003 lbu t3,3(a0) => 316c0020 andi t4,t3,0x20
code 0x800bdecc -> RAM 0x800bdecc: 316c0020 andi t4,t3,0x20 => 11800002 beqz t4,0x800bded8
code 0x800bded0 -> RAM 0x800bded0: 11800004 beqz t4,0x800bdee4 => c7300028 lwc1 $f16,40(t9)
code 0x800bded4 -> RAM 0x800bded4: 00000000 nop => 46008002 mul.s $f0,$f16,$f0
code 0x800bded8 -> RAM 0x800bded8: c4500028 lwc1 $f16,40(v0) => 832d0007 lb t5,7(t9)
code 0x800bdedc -> RAM 0x800bdedc: 46008002 mul.s $f0,$f16,$f0 => 39ad0002 xori t5,t5,0x2
code 0x800bdee0 -> RAM 0x800bdee0: 00000000 nop => 55a00001 bnezl t5,0x800bdee8
code 0x800bdee4 -> RAM 0x800bdee4: 46000482 mul.s $f18,$f0,$f0 => 46000001 sub.s $f0,$f0,$f0
code 0x800bdee8 -> RAM 0x800bdee8: 8c820000 lw v0,0(a0) => 46000482 mul.s $f18,$f0,$f0
code 0x800bdeec -> RAM 0x800bdeec: e4920034 swc1 $f18,52(a0) => e4920034 swc1 $f18,52(a0)
code 0x800bdef0 -> RAM 0x800bdef0: 00027280 sll t6,v0,0xa => 00027280 sll t6,v0,0xa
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
- Long: 23 writes, 46 lines.
- Fanfares (item jingles) are music players too, so they are silent, the
  same as the patch.

## Music and sound effects play 2 whole tones higher

**Codes:** `81127E90 3FA1`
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
address is 0x80127E90. Read in RAM (save state): 0x3F800000 (1.0). 1 write, 1 line. Original and new words (VRAM from
`oot-ntsc-1.0.map` and the ELF; RAM is where the code writes):

```
data RAM 0x80127e90 (gAudioCtx 0x80125630 + 0x2848 + 0x18, audioBufferParameters.resampleRate): 0x3F800000 (1.0) => 0x3FA10000 (1.2578125)
```

**Revisions:** US NTSC 1.0 only. Others not checked.

**Caveats:**

- Not tested.
- No D1 check is needed: this is a fixed variable, not code.
- The GameShark writes it again after the audio heap resets it.

## The sword hits enemies across most of the screen

**Codes:** `D107B4FE 4496` + `8107B4FE 46EA`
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

**Revisions:** US NTSC 1.0 only. Others not checked.

**Caveats:**

- Not tested.
- Changes instructions in `code`, which is always loaded at the same
  address. Each write has a D1 line that checks the original value
  first. The N64's instruction cache can keep running the old
  instructions for a short time. Emulators with a recompiler (dynarec)
  may not see the change; if the code does nothing, try an interpreter
  core.

## Frame advance on controller 1 (L pauses, R steps one frame)

**Codes:** `D1079166 0000` + `81079166 000C` + `D107916A 0010` + `8107916A 0020` + `D107916C 546F` + `8107916C 51E0` + `D107917C 3319` + `8107917C 3039` + `D10791A8 3049` + `810791A8 3029` + `D109AF52 002C` + `8109AF52 0014`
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

**Revisions:** US NTSC 1.0 only. Others not checked.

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
- Changes the same function as "Time moves only while a button or the
  stick is pressed". Use only one.

## Time moves only while a button or the stick is pressed

**Codes:** `D1079160 2403` + `81079160 94AE` + `D1079162 0010` + `81079162 0000` + `D1079164 94AE` + `81079164 80AF` + `D1079166 0000` + `81079166 0002` + `D1079168 31CF` + `81079168 80B8` + `D107916A 0010` + `8107916A 0003` + `D107916C 546F` + `8107916C 25EF` + `D107916E 000A` + `8107916E 0009` + `D1079170 8C88` + `81079170 2DEF` + `D1079172 0000` + `81079172 0013` + `D1079174 94B8` + `81079174 2718` + `D1079176 000C` + `81079176 0009` + `D1079178 2401` + `81079178 2F18` + `D107917A 0400` + `8107917A 0013` + `D107917C 3319` + `8107917C 01F8` + `D107917E 0400` + `8107917E 7824` + `D1079180 5721` + `81079180 2DCE` + `D1079182 0005` + `81079182 0001` + `D1079184 8C88` + `81079184 01CF` + `D1079186 0000` + `81079186 1024` + `D1079188 8C82` + `81079188 AC82` + `D107918C 2C42` + `8107918C 3C01` + `D1079190 AC82` + `81079190 0024` + `D1079192 0000` + `81079192 0821` + `D1079194 8C88` + `81079194 8C39` + `D1079196 0000` + `81079196 017C` + `D1079198 5100` + `81079198 0019` + `D107919A 0013` + `8107919A C82B` + `D107919C AC80` + `8107919C 0059` + `D107919E 0004` + `8107919E 1025` + `D10791A0 94A2` + `810791A0 03E0` + `D10791A2 0000` + `810791A2 0008` + `D10791A4 2401` + `810791A4 3842` + `D10791A6 2000` + `810791A6 0001` + `D109AF52 002C` + `8109AF52 0014`
**Patch version:** see "Time moves only while a button or the stick is pressed" in `oot_patches.md`
**Recorded:** 2026-12-05 02:52:50

**Mechanism:** The patch makes `FrameAdvance_Update` return true (run a frame)
only while any button is held or the stick is past 10 in any direction,
reads `input[0]`, and lets the pause menu run. This code rewrites the
start of `FrameAdvance_Update`:

```
lhu   t6,0(a1)        ; cur.button
lb    t7,2(a1)        ; stick_x
lb    t8,3(a1)        ; stick_y
addiu t7,t7,9
sltiu t7,t7,19        ; 1 if -9..9
addiu t8,t8,9
sltiu t8,t8,19
and   t7,t7,t8
sltiu t6,t6,1         ; 1 if no button
and   v0,t6,t7        ; 1 = no input
sw    v0,0(a0)        ; frameAdvCtx->enabled
lui   at,1
addu  at,at,a0
lw    t9,0x17C(at)    ; pauseCtx.state and debugState
sltu  t9,zero,t9
or    v0,v0,t9
jr    ra
xori  v0,v0,1
```

and changes `&input[1]` to `&input[0]` in `Play_Update`.

**Evidence:** `a0` is `&play->frameAdvCtx` (PlayState + 0x7B8). `pauseCtx` is at
0x10760 and `state`/`debugState` (two u16) at 0x1D4 in it, so the word
is at `a0` + 0x1017C. Not 0 means `IS_PAUSED`. `FrameAdvance_Update` is
only called from `Play_Update`. 35 writes, 70 lines with checks. Original and new words (VRAM from
`oot-ntsc-1.0.map` and the ELF; RAM is where the code writes):

```
code 0x80079160 -> RAM 0x80079160: 24030010 li v1,16 => 94ae0000 lhu t6,0(a1)
code 0x80079164 -> RAM 0x80079164: 94ae0000 lhu t6,0(a1) => 80af0002 lb t7,2(a1)
code 0x80079168 -> RAM 0x80079168: 31cf0010 andi t7,t6,0x10 => 80b80003 lb t8,3(a1)
code 0x8007916c -> RAM 0x8007916c: 546f000a bnel v1,t7,0x80079198 => 25ef0009 addiu t7,t7,9
code 0x80079170 -> RAM 0x80079170: 8c880000 lw t0,0(a0) => 2def0013 sltiu t7,t7,19
code 0x80079174 -> RAM 0x80079174: 94b8000c lhu t8,12(a1) => 27180009 addiu t8,t8,9
code 0x80079178 -> RAM 0x80079178: 24010400 li at,1024 => 2f180013 sltiu t8,t8,19
code 0x8007917c -> RAM 0x8007917c: 33190400 andi t9,t8,0x400 => 01f87824 and t7,t7,t8
code 0x80079180 -> RAM 0x80079180: 57210005 bnel t9,at,0x80079198 => 2dce0001 sltiu t6,t6,1
code 0x80079184 -> RAM 0x80079184: 8c880000 lw t0,0(a0) => 01cf1024 and v0,t6,t7
code 0x80079188 -> RAM 0x80079188: 8c820000 lw v0,0(a0) => ac820000 sw v0,0(a0)
code 0x8007918c -> RAM 0x8007918c: 2c420001 sltiu v0,v0,1 => 3c010001 lui at,0x1
code 0x80079190 -> RAM 0x80079190: ac820000 sw v0,0(a0) => 00240821 addu at,at,a0
code 0x80079194 -> RAM 0x80079194: 8c880000 lw t0,0(a0) => 8c39017c lw t9,380(at)
code 0x80079198 -> RAM 0x80079198: 51000013 beqzl t0,0x800791e8 => 0019c82b sltu t9,zero,t9
code 0x8007919c -> RAM 0x8007919c: ac800004 sw zero,4(a0) => 00591025 or v0,v0,t9
code 0x800791a0 -> RAM 0x800791a0: 94a20000 lhu v0,0(a1) => 03e00008 jr ra
code 0x800791a4 -> RAM 0x800791a4: 24012000 li at,8192 => 38420001 xori v0,v0,0x1
code 0x8009af50 -> RAM 0x8009af50: 2605002c addiu a1,s0,44 => 26050014 addiu a1,s0,20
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
- Long: 35 writes, 70 lines.
- Changes the same function as "Frame advance on controller 1". Use only
  one.

## The spin attack charges at once

**Codes:** `D138DFD4 4480` + `8138DFD4 3C01` + `D138DFD6 2000` + `8138DFD6 3F80` + `D138DFDA 0004` + `8138DFDA 0001`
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

## Link's house door leads to the Chamber of the Sages

**Codes:** `D11DA2BA 0211` + `811DA2BA 006B`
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

**Revisions:** US NTSC 1.0 only. Others not checked.

**Caveats:**

- Not tested.
- The PlayState address was measured once. It comes from the same
  allocation that put the player overlay at the same address in the
  title demo and in Link's house, so it should not move, but if the code
  does nothing, this is the first thing to check.
- Like the patch, the Chamber of the Sages may play a cutscene or have
  no exit, depending on the story.

## Hold B to keep swinging the sword

**Codes:** `D13925B0 8F18` + `813925B0 8F19` + `D13925B4 1700` + `813925B4 8F09` + `D13925B6 000C` + `813925B6 9E78` + `D13925B8 0000` + `813925B8 0329` + `D13925BA 0000` + `813925BA C825` + `D13925BC 9099` + `813925BC 1720` + `D13925BE 0002` + `813925BE 000A` + `D13925C0 2401` + `813925C0 9089` + `D13925C4 3C08` + `813925C4 2401` + `D13925C6 803B` + `813925C6 0002` + `D13925C8 5321` + `813925C8 5121` + `D13925D0 8D08` + `813925D0 8F08`
**Patch version:** see "Hold B to keep swinging the sword" in `oot_patches.md`
**Recorded:** 2026-12-05 02:52:50

**Mechanism:** `func_8083BB20` (`ovl_player_actor/z_player.c`) returns 1 (swing)
when `sUseHeldItem` is set. The patch adds
`|| sHeldItemButtonIsHeldDown`. This code loads both flags (they are
next to each other, at 0x808514D4 and 0x808514D8 in VRAM), ORs them,
and branches on the result. To make room, the base of the
`sControlInput` load uses `t8` (same high half) instead of its own
`lui t0`.

**Evidence:** `sHeldItemButtonIsHeldDown` is static (not in the map); it was found
from `sHeldItemButtonIsHeldDown = sUseHeldItem;`, the only code that
loads 5332 and stores 5336. In RAM the `lui` high half is 0x803B and the
low halves 0x9E74 / 0x9E78 / 0xF0D4 (relocated), which this code
uses. 12 writes, 24 lines with checks. Original and new words (VRAM from
`oot-ntsc-1.0.map` and the ELF; RAM is where the code writes):

```
 note: 0x80839c10 differs in RAM (8f189e74) from ROM (8f1814d4), relocated; using RAM
player 0x80839c10 -> RAM 0x803925b0: 8f189e74 lw t8,-24972(t8) => 8f199e74 lw t9,-24972(t8)
player 0x80839c14 -> RAM 0x803925b4: 1700000c bnez t8,0x80839c48 => 8f099e78 lw t1,-24968(t8)
player 0x80839c18 -> RAM 0x803925b8: 00000000 nop => 0329c825 or t9,t9,t1
player 0x80839c1c -> RAM 0x803925bc: 90990002 lbu t9,2(a0) => 1720000a bnez t9,0x80839c48
player 0x80839c20 -> RAM 0x803925c0: 24010002 li at,2 => 90890002 lbu t1,2(a0)
 note: 0x80839c24 differs in RAM (3c08803b) from ROM (3c088085), relocated; using RAM
player 0x80839c24 -> RAM 0x803925c4: 3c08803b lui t0,0x803b => 24010002 li at,2
player 0x80839c28 -> RAM 0x803925c8: 5321000a beql t9,at,0x80839c54 => 5121000a beql t1,at,0x80839c54
player 0x80839c2c -> RAM 0x803925cc: 00001025 move v0,zero => 00001025 move v0,zero
 note: 0x80839c30 differs in RAM (8d08f0d4) from ROM (8d086734), relocated; using RAM
player 0x80839c30 -> RAM 0x803925d0: 8d08f0d4 lw t0,-3884(t0) => 8f08f0d4 lw t0,-3884(t8)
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

## Every arrow is a fire arrow

**Codes:** `D138AEFE 000B` + `8138AEFE 0009` + `D138AF26 0002` + `8138AF26 0003`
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
- Changes the same instructions as "Every arrow is an ice arrow". Use
  only one.

## Every arrow is an ice arrow

**Codes:** `D138AEFE 000B` + `8138AEFE 0009` + `D138AF26 0002` + `8138AF26 0004`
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
- Changes the same instructions as "Every arrow is a fire arrow". Use
  only one.

## Link walks through walls

**Codes:** `D139E6CA 0026` + `8139E6CA 001F` + `D139E71E 0039` + `8139E71E 0038` + `D139E74E 003C` + `8139E74E 003E` + `D139E75E 0002` + `8139E75E FFFA`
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
- Unlike the patch, this also clears `BGCHECKFLAG_PLAYER_WALL_INTERACT`
  every frame. The player code only sets that bit when
  `BGCHECKFLAG_WALL` is set, so nothing changes.
- Unlike the patch, the ceiling is also checked while Link walks
  through a door (`Player_Action_80845EF8`) and in
  `Player_Action_80845CA4`. Before, those two actions skipped it.

## All floors are slippery like ice

**Codes:** `D139FE48 5521` + `8139FE48 5529`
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

## Adult Link rides his horse backwards

**Codes:** `D13A3A44 51A0` + `813A3A44 11A0` + `D13A3A46 0003` + `813A3A46 0002` + `D13A3A50 8FA7` + `813A3A50 84E2` + `D13A3A52 004C` + `813A3A52 00B6` + `D13A3A94 84E2` + `813A3A94 384F` + `D13A3A96 00B6` + `813A3A96 8000` + `D13A3A98 A602` + `813A3A98 A60F`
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

## Every chest opens with the short kick

**Codes:** `D13952D0 1081` + `813952D0 1000`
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
