---
id: "25ce757d-6df9-4754-828a-2537ff054553"
name: "FluidPlayer API Attempt"
micro_summary: "Attempted to replace custom MIDI parser with FluidSynth's native fluid_player API via fluid_player_add_mem(). Embedded FluidSynth's player API hangs — incompatibility vs system fluidsynth 2.5.4. Not needed anyway — bugs were in event handling loop, not MIDI parsing."
status: "discarded"
see_also: []
scope: "Attempted to replace custom MIDI parser with FluidSynth's native fluid_player API via fluid_player_add_mem(). Embedded FluidSynth's player API hangs — incompatibility vs system fluidsynth 2.5.4. Not needed anyway — bugs were in event handling loop, not MIDI parsing."
discard_reason: "Embedded FluidSynth's fluid_player_add_mem() hangs — API incompatibility vs system fluidsynth 2.5.4. Not needed anyway — the bugs were in pre_render_song event handling (timing, program_select, controller filtering), not in MIDI parsing. All those were fixed in-place. Replacing the entire parser with fluid_player would be a heavy solution to a problem that didn't exist in the parser."
position: 4096
---
