---
id: "5f6d847c-3192-434a-bcaa-003152c96480"
name: "Strip FluidSynth from binary"
micro_summary: "Remove libfluidsynth, SC-55.SF2 load, and all pre_render_song() code from i_android_music.c. Saves ~1.5MB binary + 10MB SC-55.SF2 RAM at runtime. FluidSynth is now build-time only — only needed on desktop for render_all.sh."
status: "not_examined"
see_also: []
scope: "Remove libfluidsynth, SC-55.SF2 load, and all pre_render_song() code from i_android_music.c. Saves ~1.5MB binary + 10MB SC-55.SF2 RAM at runtime. FluidSynth is now build-time only — only needed on desktop for render_all.sh."
position: 2048
---
