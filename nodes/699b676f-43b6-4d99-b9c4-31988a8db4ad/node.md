---
id: "699b676f-43b6-4d99-b9c4-31988a8db4ad"
name: "SC-55 SoundFont"
micro_summary: "SC-55 SoundFont integration: runtime SF2 loader that maps SC-55 samples to MIDI programs, replacing additive-synthesis wavetables with authentic Roland sample playback. sf2_loader.c/h parses SC-55.SF2 at startup, loads samples on demand. 683 sample headers (46-byte stride, SC-55 non-standard layout), per-preset zone parsing. music_render() uses sample pitch-shifting, looping, and ADSR envelopes."
status: "in_progress"
see_also: []
scope: "SC-55 SoundFont integration: runtime SF2 loader that maps SC-55 samples to MIDI programs, replacing additive-synthesis wavetables with authentic Roland sample playback. sf2_loader.c/h parses SC-55.SF2 at startup, loads samples on demand. 683 sample headers (46-byte stride, SC-55 non-standard layout), per-preset zone parsing. music_render() uses sample pitch-shifting, looping, and ADSR envelopes."
position: 5120
---
## SC-55 SoundFont Integration

Replaces additive-synthesis wavetables with authentic Roland SC-55 samples. The SC-55.SF2 file (10.4MB, ~262 presets, ~255 instruments, 683 sample headers) is loaded at runtime from the device filesystem.

### Implementation

- **sf2_loader.c/h**: Runtime SF2 parser. Walks RIFF/SF2 structure, parses phdr/pbag/pgen for program→zone→sample mapping, loads sample PCM data on demand from the smpl chunk.
- **i_android_music.c changes**: `note_on()` calls `sf2_get_sample()` instead of `gm_to_wavetable()`. Render loop uses sample playback with linear interpolation, pitch-shifting relative to orig_key, and sample loop points for sustained notes. ADSR envelopes retained for note-off behavior.
- **Binary impact**: +9KB for parser code. No new build dependencies. SC-55.SF2 file kept on device at `/data/local/bin/SC-55.SF2`.

---

### 2026-05-19 06:29 UTC

### 2026-05-18 — Sample count, keyRange, zone pairing corrections

Three major discoveries this session that overturned previous assumptions:

1. **shdr fields are SAMPLE COUNTS (standard SF2)** — not byte offsets. The "byte offset fix" (a70c063) was wrong. Fixed: sf2_get_sample_data() now multiplies by 2 for byte offsets. Proved via WAV dump comparison.

2. **pgen KEY_RANGE is single-note encoding** — SC-55 uses single-note values [val], not packed (lo<<8)|hi. The "packed encoding correction" was wrong and reverted.

3. **pgen zones need pairing** — SC-55's pgen has alternating SAMPLE_ID + KEY_RANGE records (one per MIDI note). Each pbag zone has count=1 (one generator), so per-zone parsing gets only SAMPLE_ID or KEY_RANGE, not both. Fixed by pairing consecutive pgen records globally — but this was a wrong path that gave all 128 programs the same 130 zones. The correct path was per-preset zone parsing.

### 2026-05-19 14:37 UTC

## 2026-05-19 — Per-preset zone parsing, instrument chain resolved, ADSR/LPF ruled out

### What changed this session

1. **Confirmed op=0x30 = direct sample index** — Wrote test_per_preset.c and test_inst_chain.c. 89/95 unique values in sample range. No pgen INSTRUMENT (0x28) refs. SC-55 uses flat preset→sample mapping.

2. **Per-preset zone parsing implemented** — Replaced global pgen pairing with per-preset pbag→pgen zone building. sf2_loader.c: each preset now gets its own sample assignments. Verified different samples per instrument (Piano→372, Bass→338, Violin→294). WAV output different by 12.7% RMS.

3. **ADSR/LPF ruled out as root cause** — LPF has zero measurable effect. Flat ADSR only 3% RMS delta. Not the cause of wrong timbres.

4. **Bug fix: sf2_free() double-free** — Fallback sharing made multiple programs point to same zone array. Fixed with unique-pointer tracking.

### Current state (as of previous session)

Per-preset zones are correct code but timbres still wrong. Leading hypothesis at the time: shdr field layout within 46-byte stride may have shifted offsets. (This was later discarded — offsets verified correct.)

### Files modified
- `src/device/sf2_loader.c` — per-preset zone parsing rewrite, sf2_free() double-free fix
- `tools/test_per_preset.c` — NEW diagnostic: per-preset pgen zone analysis
- `tools/test_inst_chain.c` — NEW diagnostic: inst/ibag/igen chain tracer

---

### 2026-05-19 16:18 UTC

Three separate fixes were identified and applied this session. None resolved the E1M2 corruption.

### 2026-05-19 18:06 UTC

### 2026-05-19 — Root cause found: OP41 direct note assignment

**ROOT CAUSE:** SC-55 uses op=41 (keyRange) as per-zone direct MIDI note number, NOT a key range. Each zone pairs SAMPLE_ID(op=48)+OP41(note). Old nearest-orig_key zone builder assigned wrong samples to almost every note across all programs.

**What was proved:**
- Single-note rendering pipeline verified correct (test_scale — 6/7 instruments beautiful)
- Sample data loading verified correct (sample 294 plays beautifully; short samples genuinely short)
- All 127 bank-0 GM presets exist (earlier tool bug suggested otherwise)
- Polyphonic mixing ruled out (test_poly/test_mono used same wrong zone mapping — couldn't isolate mixing vs mapping)

**Fix applied:** sf2_loader.c zone builder rewritten to use OP41-based direct note→sample mapping. Pending audio confirmation via render_e1m2.