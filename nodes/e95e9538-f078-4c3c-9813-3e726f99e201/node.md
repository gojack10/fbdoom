---
id: "e95e9538-f078-4c3c-9813-3e726f99e201"
name: "Offline Pre-render Strategy"
micro_summary: "Implemented: build-time fluidsynth CLI rendering → mono PCM (32 songs, 380MB). Runtime loads from /data/local/bin/music/ on-demand. Zero per-tick DSP, ±27ms drift. Remaining: strip FluidSynth, AudioTrack robustness, load benchmarks."
status: "in_progress"
see_also: []
scope: "Implemented: render all DOOM songs at build time via fluidsynth CLI (44100Hz poly=128), ship as mono PCM files, load on-demand at level change. Tradeoff: desktop CPU (render once) vs device storage (380MB for 32 songs). Remaining work as children."
position: 1024
---
## 2026-05-22 — CPU vs memory tradeoff

The Fascinate has 378MB RAM and a 1GHz Cortex-A8 single-core. On-device pre-render of all 30 DOOM songs at 44100 Hz takes 2-3 minutes each = 60-90 minutes total CPU time. Unacceptable at load time.

Offline pre-render shifts CPU cost to the desktop:
- Render all songs at build time using system fluidsynth CLI
- Compress with OGG (~5:1 ratio, ~50-80MB total for 30 songs)
- Ship as mono PCM/OGG files in APK
- Load on-demand at level change — only one song in memory at a time
- Cache recently played songs, evict on memory pressure

Next agent: evaluate compression format, on-demand loading strategy, cache size limits.

---

### 2026-05-24 23:05 UTC

## 2026-05-24 — Implemented

Offline pre-render is now implemented and deployed.

### Build pipeline (tools/render_all.sh)
- Extracts MUS lumps from DOOM.WAD → converts to MIDI via mus2midi.cpp
- Renders MIDI→WAV via system fluidsynth CLI at 44100Hz poly=128 with SC-55.SF2
- Strips WAV header → mono int16 PCM (averages L+R if stereo)
- 32 songs total, 380MB raw PCM

### Runtime (i_android_music.c)
- `I_RegisterSong` now loads PCM from `/data/local/bin/music/D_<name>.pcm` instead of calling `pre_render_song()`
- On-demand loading: one song in RAM at a time (~23MB max)
- Memory leak fix: frees old pcm_data + events before allocating new buffers (was causing enobufs AudioTrack crash)
- Timing verified: ±27ms drift over sustained playback

### Decisions
- Raw PCM over OGG: storage is cheap (1.3GB free on /data/), decode CPU is not free on Cortex-A8
- On-demand over preload: one song at a time, free before load