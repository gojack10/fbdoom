---
id: "cc2e33d2-e1cf-4839-bec9-54c5ec278dd0"
name: "FluidSynth -O2 and linear interp crash on device"
micro_summary: "Two FluidSynth optimizations that work on Mac but crash on Samsung Fascinate: -O2 compile flag for FluidSynth library, and linear interpolation mode (synth.interp=1)."
status: "resolved"
see_also: []
scope: "Two FluidSynth optimizations that work on Mac but crash on Samsung Fascinate: -O2 compile flag for FluidSynth library, and linear interpolation mode (synth.interp=1)."
position: 2048
---
Both cause SIGSEGV in music_render+196, fault address 0x00000018 (null pointer + offset 24 bytes), thread 9782 (doom music thread).

-O2 on FLUID_CCFLAGS: compiled FluidSynth with -O2 instead of -g only. Crashed immediately on device.
Linear interpolation: fluid_settings_setint(settings, "synth.interp", 1). Crashed even with FluidSynth at -g only.

Both reverted. Only the original three optimizations remain stable:
- fluid_synth_reverb_on(synth, 0, 0) — disable reverb
- fluid_settings_setint(settings, "synth.chorus", 0) — disable chorus  
- fluid_synth_set_polyphony(synth, 32) — cap polyphony

Root cause unknown. Could be ARMv7 SIMD interaction, calling convention mismatch with -O2, or FluidSynth bug triggered by linear interp on Cortex-A8. Music still laggy — no further optimizations found that don't crash.