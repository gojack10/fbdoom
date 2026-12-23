---
id: "439e13c5-bd0a-4062-a9fe-64414ac4c07f"
name: "FluidSynth ground truth: MUS→MIDI is correct"
micro_summary: "Convert MUS to standard MIDI file, play through FluidSynth with SC-55.SF2. If it sounds perfect, the problem is 100% in our custom renderer, not the MUS→MIDI conversion or instrument mapping."
status: "resolved"
see_also: []
scope: "Convert MUS to standard MIDI file, play through FluidSynth with SC-55.SF2. If it sounds perfect, the problem is 100% in our custom renderer, not the MUS→MIDI conversion or instrument mapping."
position: 1024
---
## 2026-05-22 — MUS→MIDI conversion confirmed correct after GZDoom alignment

Converted MUS to standard MIDI file using our mus2midi.cpp (aligned with GZDoom's midisource_mus.cpp). Played through system fluidsynth CLI with SC-55.SF2.

RESULT: PERFECT — identical to GZDoom playback. User confirmed "ITS PERFECT SOUNDING ITS PERFECT".

PROVES:
(1) MUS→MIDI conversion is CORRECT after aligning with GZDoom — three differences fixed: controller handling (dropped t>=10), sysevent handling (filtered most), note-off masking. See child node MUS→MIDI Conversion Alignment for details.
(2) DOOM instrument numbers work with SC-55.SF2 via fluid_synth_program_change() — no remapping needed.
(3) Our custom pre_render_song event loop had bugs in timing, program_select, and controller handling. All fixed in-place — see children under FluidSynth integration for details.

## 2026-05-20 — Original discovery (prior session)

Converted MUS to standard MIDI file using our MUS→MIDI converter. Played through FluidSynth with SC-55.SF2.

RESULT: PERFECT — identical to GZDoom playback.

CONCLUSION at that time: MUS→MIDI conversion is correct. Custom renderer is the problem. This was confirmed — the MUS→MIDI conversion was correct at the MUS→MIDI level but had minor differences from GZDoom's implementation that were fixed in this session (2026-05-22).