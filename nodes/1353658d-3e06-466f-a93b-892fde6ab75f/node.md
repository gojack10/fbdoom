---
id: "1353658d-3e06-466f-a93b-892fde6ab75f"
name: "Reverb+chorus disable + polyphony cap"
micro_summary: "Reduce FluidSynth DSP overhead by disabling effects and capping polyphony"
status: "resolved"
see_also: []
scope: "Reduce FluidSynth DSP overhead by disabling effects and capping polyphony"
position: 2048
---
Three one-line changes in I_InitMusic():
1. fluid_synth_reverb_on(synth, 0, 0) — disable reverb
2. fluid_settings_setint(settings, "synth.chorus", 0) — disable chorus
3. fluid_synth_set_polyphony(synth, 32) — cap polyphony at 32

Result: 54% speedup (17ms → 7.7ms per batch). Mixer now ahead of real-time (7.7ms render for 11.6ms audio).

WHY: reverb/chorus are pure DSP overhead for DOOM music that doesn't need effects. 256 polyphony default wastes voice allocation when only ~29 voices are used.

IMPLEMENTED: code committed, binary deployed to device.