---
id: "0412bbcc-b02a-4e9f-a0a8-b271231819c1"
name: "Instrument Synthesis"
micro_summary: "GM program→wavetable mapping + additive sine-harmonic synth + per-instrument ADSR + per-note one-pole low-pass filter"
status: "resolved"
see_also: []
scope: "GM program→wavetable mapping, additive sine-harmonic synthesis, per-instrument ADSR, and per-note one-pole low-pass filter. Extends the software MIDI synth with instrument-class-specific timbres."
position: 4096
---
## Instrument Synthesis

Extends the software MIDI synth with instrument-class-specific timbres. Built in four phases:

### Phase 1 — Program Change Tracking
Added `channel_programs[16]` array. MIDI program change events are now stored per channel instead of ignored. Used for wavetable selection on note-on.

### Phase 2 — GM Instrument Wavetables
Replaced 4 identical sine wavetables with 14 instrument classes via `gm_to_wavetable()` mapping:
- Piano, Chromatic Percussion, Organ, Guitar, Bass, Strings, Brass, Reed, Synth Lead, Synth Pad, FX, Ethnic, Percussion, Sound FX
- Each wavetable built from additive sine harmonics with distinct amplitude profiles
- No waveform discontinuities — no crackle when notes sum
- Normalized to prevent clipping

### Phase 3 — Per-Instrument ADSR Profiles
Added `adsr_table[14][4]` with attack/decay/sustain/release times per instrument class. `inst_class` field on `active_note_t` set at note-on from channel program. Used in `note_on()`, `note_off()`, `advance_envelopes()`, render loop envelope transitions, loop restart, and `I_StopSong()`.

### Phase 4 — Per-Note One-Pole Low-Pass Filter
Added `lp_cutoff_table[14]` and `lp_state` on `active_note_t`. Applied after wavetable lookup in render loop. Cutoff per class: bass=0.15 (darkest), lead=0.60 (brightest). Eliminates harsh high-frequency content on bass/pad/reeds.

### Files changed
- `src/device/i_android_music.c` — all changes in this file
- 4 commits: program change tracking, wavetables, ADSR+filter, filter order fix

---

### 2026-05-18 20:07 UTC


### Superseded

This node describes the additive-synthesis wavetable approach. As of 2026-05-18, it has been replaced by [SC-55 SoundFont](../699b676f-43b6-4d99-b9c4-31988a8db4ad/node.md) which uses authentic Roland SC-55 sample playback. The wavetable code remains in the binary as a fallback for programs without an SC-55 mapping.