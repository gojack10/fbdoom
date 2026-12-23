---
id: "35e3bb64-0354-4601-92f4-35105c05e901"
name: "I_TermLog callback bridge"
micro_summary: "Decoupling decision so game code (p_inter, p_mobj, p_doors, s_sound, z_zone, g_game) does not depend on which video backend is active. The video backend registers a function pointer at init time; game code calls `I_TermLog(fmt, ...)` which fans out to the registered renderer. Allows the same event-stream logging to flow into either the Android FB terminal or the Mac SDL terminal without #ifdef."
status: "resolved"
see_also: []
scope: "Decoupling decision so game code (p_inter, p_mobj, p_doors, s_sound, z_zone, g_game) does not depend on which video backend is active. The video backend registers a function pointer at init time; game code calls `I_TermLog(fmt, ...)` which fans out to the registered renderer. Allows the same event-stream logging to flow into either the Android FB terminal or the Mac SDL terminal without #ifdef."
position: 1024
---
Game code (p_inter, p_mobj, p_doors, s_sound, z_zone, g_game, etc.) does not depend on which video backend is active. The video backend registers a function pointer at init time:

```c
extern void (*I_TermLog)(const char *fmt, ...);
```

Game code calls `I_TermLog("fired pistol")` or `I_TermLog("killed mobj %d (wpn %d)", target->type, weapon)` and the registered renderer (Android FB panel or Mac SDL panel) fans the event into the on-screen terminal.

**Why this matters**:
- No `#ifdef ANDROID` / `#ifdef MAC` scattered across game files
- Adding a new backend in the future just requires implementing the same callback signature
- Game code stays portable and the event stream coverage is identical across backends
- Was already a one-shot decision but worth crystallizing because it shaped 30+ touch-points across the codebase

Hooked at all the gameplay/technical event sites: weapon fire, mobj death/spawn/pickup, player damage, door open, secret found, level start/exit, sound trigger, large Z_Malloc, time milestones.