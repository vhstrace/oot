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
