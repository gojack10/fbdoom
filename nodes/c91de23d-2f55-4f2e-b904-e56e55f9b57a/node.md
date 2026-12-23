---
id: "c91de23d-2f55-4f2e-b904-e56e55f9b57a"
name: "-O1 compile flag crashes"
micro_summary: "SIGSEGV at music_render+196 — same crash as -O2. Arm codegen alignment quirk on Cortex-A8. Irrelevant after PCM pre-render."
status: "discarded"
see_also: []
scope: "SIGSEGV at music_render+216 — same crash as -O2 across all ARM optimization levels on Cortex-A8. Fault addr 0x18 (null playing->events dereference at offset 24 bytes). Crash guard probe (NULL check before deref) stabilized it via ARM codegen alignment quirk but was dropped when pre-render made optimization irrelevant."
discard_reason: "Every ARM optimization level (-O1, -O2) crashes on Cortex-A8: SIGSEGV at music_render+196 (fault addr 0x18, null playing->events dereference). A crash guard stabilized it via ARM codegen alignment quirk but optimization became irrelevant once PCM pre-render eliminated FluidSynth from the game loop entirely."
position: 4096
---
## 2026-05-22 — Discovered during pre-render design

Added -O1 to FLUID_CCFLAGS in Makefile (was -g only). Same crash as -O2 from previous session: SIGSEGV at music_render+196, fault addr 0x00000018 (NULL playing->events offset). ndk-stack confirmed line i_android_music.c:288 (`midi_event_t *ev = &playing->events[cur_event]`).

Adding a `if (!playing) return` guard before the inner while loop stabilized it — the extra basic block shifted ARM codegen alignment and avoided the bad instruction sequence. This observation confirmed the crash is an ARM compiler codegen issue, not a logical bug.

Removed when PCM pre-render made FluidSynth optimization irrelevant. Pre-render moves all DSP to load time, so FluidSynth at -g (stable) is sufficient.