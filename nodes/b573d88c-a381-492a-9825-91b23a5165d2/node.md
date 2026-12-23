---
id: "b573d88c-a381-492a-9825-91b23a5165d2"
name: "Timing baseline probe"
micro_summary: "Establish baseline FluidSynth render time on Cortex-A8 with clock_gettime instrumentation"
status: "resolved"
see_also: []
scope: "Establish baseline FluidSynth render time on Cortex-A8 with clock_gettime instrumentation"
position: 1024
---
clock_gettime(CLOCK_MONOTONIC) around fluid_synth_write_float in music_render().

Baseline (2000 samples, E1M1):
- total_avg=17,037µs per music_render call (512 samples at 44100Hz = 11.6ms of audio)
- fs_avg=15,667µs spent in fluid_synth_write_float
- fs_max=180,099µs (song transitions)
- Active voices: 25-29 during E1M1
- Default polyphony: 256

Mixer was behind real-time: 17ms to render 11.6ms of audio → ~84% CPU for music alone on single-core Cortex-A8.