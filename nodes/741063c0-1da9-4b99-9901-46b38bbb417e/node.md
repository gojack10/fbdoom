---
id: "741063c0-1da9-4b99-9901-46b38bbb417e"
name: "FluidSynth slow on ARMv7a"
micro_summary: "FluidSynth DSP was too slow on Cortex-A8 (17ms/batch for 11.6ms audio). SOLVED: PCM pre-render at load time eliminates per-tick DSP entirely. Children document optimization attempts and the winning structural fix."
status: "in_progress"
see_also: []
scope: "FluidSynth DSP was too slow on Cortex-A8 (17ms/batch for 11.6ms audio). SOLVED: PCM pre-render at load time eliminates per-tick DSP entirely. Children document optimization attempts and the winning structural fix."
position: 4096
---
## 2026-05-20 — First observed during FluidSynth return-value fix testing

After fixing the return-value bug (fluid_synth_write_float returns FLUID_OK, not sample count), music renders audibly for the first time. However, both music and SFX are severely laggy — the game loop is CPU-bound on the Fascinate's 1GHz Cortex-A8.

### Observations
- music_render calls fluid_synth_write_float each tick with buf_size ~200-315 samples
- 13-15 active FluidSynth voices during E1M1 intro
- max_sample values range 3000-11000 (healthy signal)
- First-time music audio confirmed: user heard SoundFont timbres clearly but with severe slowdown

### Open questions
- Is FluidSynth's DSP rendering too heavy for Cortex-A8?
- Could reducing polyphony or disabling reverb/chorus help?
- Would pre-rendering music to PCM at song load eliminate the per-tick overhead?
- Is there a simpler synth path (e.g., the custom additive renderer that was replaced)?