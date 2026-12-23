---
id: "815cc6c0-ac51-436a-bc5d-f88bd0da00da"
name: "Music Backend"
micro_summary: "Software MIDI synth: MUS→MIDI → wavetable instrument synthesis → per-sample envelopes → fractional tick timing → mixed into SFX AudioTrack. No sleep in mixer loop. All distortion fixed. Volume solved via ALSA mixer + Voodoo Sound."
status: "in_progress"
see_also: []
scope: "Software MIDI synth that renders DOOM music to PCM. MUS lumps converted to MIDI via mus2midi.cpp → wavetable instrument synthesis → mixed into SFX AudioTrack. Tick-based rendering with fractional accumulation. Per-sample envelopes. GM instrument wavetables via additive sine-harmonic synthesis. See children for implementation details."
warnings: "Never sleep in mixer loop — AudioTrack buffer is the timing reference. Sleeping desynchronizes fill/drain rates, causing buffer underrun → slow motion.\nAlways reset tick_frac to 0.0 on song change (I_PlaySong, I_InitMusic). Carryover from previous song corrupts tick timing for the new song."
position: 3072
---
## Architecture

DOOM music is stored as MUS lumps in the WAD. The chain is:

1. **MUS→MIDI conversion** — `mus2midi.cpp` / `i_mus_convert.cpp` converts MUS to MIDI format 0. Called at `I_RegisterSong` time.
2. **MIDI event parsing** — Parses format 0 single-track MIDI into sorted event list (note on/off, tempo, program change, control change).
3. **Wavetable instrument synthesis** — GM program numbers select from 14 instrument wavetables (piano, organ, bass, strings, brass, reed, lead, pad, FX, percussion, etc.). Each wavetable is built from additive sine harmonics with distinct amplitude profiles — no waveform discontinuities. Linear interpolation between wavetable samples for smooth low notes.
4. **Per-sample envelopes** — ADSR envelope advances sample-by-sample, not batch-by-batch. Eliminates clicking on note boundaries.
5. **Tick-based rendering with fractional accumulation** — Tick timing jitter from batch-boundary truncation is eliminated by accumulating fractional samples in `tick_frac`. Each tick's duration averages to exactly `samples_per_tick` over multiple batches.
6. **Mixer integration** — `music_render()` is called from the SFX mixer thread. Music PCM is summed into the int32 accumulation buffer alongside SFX channels. No separate music thread or AudioTrack.

## Key fixes that eliminated distortion

- **No sleep in mixer loop** — AudioTrack buffer absorbs timing jitter. Sleeping caused buffer underrun → slow motion.
- **Per-sample envelopes** — Batch-boundary gain stepping caused audible clicking.
- **Fractional tick accumulation** — Tick truncation at batch boundaries (315→197 samples) created 140Hz envelope modulation audible as constant-pitch distortion on low notes.
- **Pure sine waveforms** — Square/saw/triangle discontinuities created broadband clicks when summed across notes.
- **SFX gain halved** (256→128) — Left headroom for music without clipping.
- **DC blocking filter** — Removed DC offset causing asymmetric speaker distortion.

## Files

- `src/device/i_android_music.c` — main music backend (C)
- `src/i_mus_convert.cpp` — MUS→MIDI wrapper (C++, extern "C")
- `src/mus2midi.cpp` — MUS format parser (C++)
- `src/mus2midi.h` — MUSHeader definition, ProduceMIDI declaration
- `src/tarray.h` — TArray template used by mus2midi
- `src/m_alloc.h` — M_Malloc/M_Free wrappers (uncommented in tarray.h)