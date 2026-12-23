---
id: "70209d80-0bf6-44dc-a303-1384aa82b6b5"
name: "Synchronous PCM pre-render"
micro_summary: "SUPERSEDED — on-device pre-render was correct architecture but unusable on Cortex-A8 (2-3 min/song). Replaced by offline pre-render (render at build time, load PCM on-demand)."
status: "in_progress"
see_also: []
scope: "FluidSynth renders entire song to mono int16 PCM buffer at 44100 Hz during I_RegisterSong. music_render() reads from buffer with linear interpolation — zero FluidSynth DSP during gameplay. Tradeoff: 2-3 minute freeze per song at load time on 1GHz Cortex-A8. Quality target is full 44100 Hz SC-55.SF2 — sample rate reduction degrades audio unacceptably."
position: 3072
---
## 2026-05-22 — Structural fix: remove FluidSynth from game loop

### Architecture

Instead of calling fluid_synth_write_float() every audio tick (512 mixer batches at 44100 Hz), render the entire song to a mono int16 PCM buffer at I_RegisterSong time and read from the buffer during playback.

**song_t additions:** `int16_t *pcm_data`, `int pcm_length`
**New function:** `pre_render_song(song_t *s, fluid_synth_t *synth)` — iterates all MIDI events tick-by-tick, calls fluid_synth_write_float for each tick, writes to growing PCM buffer
**New music_render():** simple loop reading from PCM buffer with linear interpolation between nearest samples. Calls fluid_synth_* zero times.

### Performance

- **Pre-render rate:** ~302K samples/sec on Cortex-A8
- **Intro (960 ticks):** 6.9 sec, 302K samples
- **E1M5 (22960 ticks):** ~2.7 min, 7.2M samples
- **E1M1 (13440 ticks):** ~45 sec est, ~4.7M samples
- **Playback:** zero lag, no audio stutter, no FluidSynth overhead

### Tradeoffs

- **Pro:** Zero per-tick audio DSP. Flawless playback.
- **Con:** 2-3 minute freeze per song at load time. Background threading tried and failed (see child).
- **Memory:** ~5-10MB per song as int16 PCM (44100 Hz, mono). SC-55.SF2 (~10MB) stays in RAM during pre-render only.

### 2026-05-24 23:05 UTC

## 2026-05-24 — Superseded by offline pre-render

This approach was architecturally correct (removes FluidSynth DSP from the game loop) but unusable on the Cortex-A8. E1M5 took 112 seconds to render for 164 seconds of audio — 5+ minute load times for the full song list.

Replaced by [Offline Pre-render Strategy](../e95e9538-f078-4c3c-9813-3e726f99e201/node.md): render all songs at desktop build time via fluidsynth CLI, ship as PCM files, load on-demand.