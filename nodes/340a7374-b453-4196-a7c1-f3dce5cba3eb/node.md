---
id: "340a7374-b453-4196-a7c1-f3dce5cba3eb"
name: "Instrument Mapping Fix"
micro_summary: "program_select(synth, chan, 0, 0, preset) with hardcoded sfont_id=0 — SC-55.SF2 gets id=1, so programs selected from wrong SoundFont. Fixed with fluid_synth_program_change() matching GZDoom's approach."
status: "resolved"
see_also: []
scope: "program_select(synth, chan, 0, 0, preset) with hardcoded sfont_id=0 — SC-55.SF2 gets id=1, so programs selected from wrong SoundFont. Fixed with fluid_synth_program_change() matching GZDoom's approach."
position: 3072
---
## 2026-05-22 — program_select bug

`fluid_synth_program_select(synth, chan, 0, 0, preset)` was called with hardcoded sfont_id=0. SC-55.SF2 loads with sfont_id=1 (verified via debug output), so program selections went to the default SoundFont instead of SC-55.SF2.

Result: synths/guitars/bass from SC-55 were never selected — everything fell back to piano (program 0). Percussion (channel 10) worked because it uses a different FluidSynth drum mapping that doesn't depend on program changes.

Fix: use `fluid_synth_program_change(synth, chan, preset)` instead — this function uses the currently loaded SoundFont automatically, matching GZDoom's approach.