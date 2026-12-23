---
id: "85bb6249-9e11-4d22-9a0f-4e3ec2b4142c"
name: "Background thread pre-render"
micro_summary: "Move PCM pre-render to background thread to avoid load-time freeze. Three threading approaches all crashed (details in content). Root causes: FluidSynth C++ internals unreliable on Gingerbread libcpp in pthread context; per-thread SF2 loading too expensive on 378MB device. Deferred until pre-render timing is fast enough that threading may be optional."
status: "deferred"
see_also: []
scope: "Move PCM pre-render to background thread to avoid load-time freeze. Three threading approaches all crashed (details in content). Root causes: FluidSynth C++ internals unreliable on Gingerbread libcpp in pthread context; per-thread SF2 loading too expensive on 378MB device. Deferred until pre-render timing is fast enough that threading may be optional."
deferred_reason: "Until pre-render timing is optimized AND the 1GHz single-core has enough headroom for a render thread alongside game logic + audio. Three approaches tried and all crashed on this Gingerbread platform. Focus first on making pre-render fast enough that threading may not be needed."
position: 1024
---
## 2026-05-22 — Cross-cutting observation: FluidSynth + pthread crash

Even without -O1, putting FluidSynth calls in a pthread on Gingerbread libcpp causes crashes in fluid_rvoice_event_dispatch (NULL function pointer in C++ mutex internals). The -O1 crash and the threading crash may share the same root cause: FluidSynth's C++ internals don't compile to stable ARMv7 code on this NDK/libcpp combination on the Cortex-A8.

All three threading approaches hit this or related crashes:
1. **Shared global synth + mutex**: R_ScaleFromGlobalAngle SIGSEGV in Doom rendering code — likely memory corruption or CPU timing shift from background thread load, not a direct FluidSynth crash
2. **Per-thread synth + per-thread sfload**: fluid_rvoice_event_dispatch NULL function pointer — C++ mutex internals crash in pthread context
3. **Per-thread synth (reuse global SF2)**: R_ScaleFromGlobalAngle SIGSEGV again — same as #1

Conclusion: until pre-render timing is fast enough that threading is optional, don't pursue this path. The Gingerbread+Cortex-A8 combination has too many failure modes for pthread+FluidSynth.