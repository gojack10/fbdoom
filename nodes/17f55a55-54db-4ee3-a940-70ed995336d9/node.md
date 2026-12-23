---
id: "17f55a55-54db-4ee3-a940-70ed995336d9"
name: "Backward-movement bug"
micro_summary: "Uncertain-status bug. ARM `char` defaults unsigned, which made `ticcmd_t.forwardmove` wrap negative movement to huge positives → pushing back propelled the player forward at mach speed. Applied fix: `signed char` in `d_ticcmd.h`. Last device test (chat 05:22) showed STILL BROKEN. Added BUILD/THRUST debug logging that never printed. User pivoted to joystick rendering work and the bug was never re-tested. Verify before claiming closed."
status: "resolved"
see_also: []
scope: "Uncertain-status bug. ARM `char` defaults unsigned, which made `ticcmd_t.forwardmove` wrap negative movement to huge positives → pushing back propelled the player forward at mach speed. Applied fix: `signed char` in `d_ticcmd.h`. Last device test (chat 05:22) showed STILL BROKEN. Added BUILD/THRUST debug logging that never printed. User pivoted to joystick rendering work and the bug was never re-tested. Verify before claiming closed."
position: 6144
---
## 2026-05-16 Investigation + Cleanup

**Findings:**
- `signed char` fix in `d_ticcmd.h` is applied (both `forwardmove` and `sidemove`)
- `-fsigned-char` compile flag is absent from Makefile — but redundant since struct fields are explicitly typed
- BUILD debug logging (`g_game.c:433`) and THRUST debug logging (`p_user.c:164`) still in code, writing to `/data/local/tmp/`
- Redundant `(signed char)` casts on `cmd->forwardmove`/`cmd->sidemove` in `p_user.c` `P_Thrust` calls

**Actions taken:**
- Removed BUILD debug block from `g_game.c` (fopen/fprintf to move_debug.log)
- Removed THRUST debug block from `p_user.c` (fopen/fprintf to thrust_debug.log)
- Removed `#include <stdio.h>` from `p_user.c` (was only needed for debug logging)
- Stripped redundant `(signed char)` casts from `P_Thrust` calls in `p_user.c`
- Clean build verified, no new warnings
- Committed: `fix(movement): remove debug logging and redundant signed casts`

**Verdict:** Code is clean. The `signed char` struct fix should prevent the unsigned-wraparound bug. However, **on-device backward-movement test was never performed** — the bug was last observed broken at chat 05:22, debug logging never printed, then user pivoted to joystick work. Node stays open until someone builds, deploys, and pushes backward on the device.