---
id: "0c62fd34-01ad-46a6-a4c0-95d5e59951a6"
name: "Mac diagnostic test harness"
micro_summary: "Two standalone Mac tools created 2026-05-18 for offline SF2 debugging without Android device. tools/test_sf2_lookup.c exercises sf2_loader.c (zone map, sample data, render sim). tools/sf2_play.c is a full SDL audio callback player with note_on/off, ADSR envelopes, LPF, and hardcoded DOOM melody events. Proved loader works in isolation (260/260 hits, non-zero render). Enabled iterative debug cycle: segfault → distortion → clicks → noise."
status: "resolved"
see_also: []
scope: "Two standalone Mac tools created 2026-05-18 for offline SF2 debugging without Android device. tools/test_sf2_lookup.c exercises sf2_loader.c (zone map, sample data, render sim). tools/sf2_play.c is a full SDL audio callback player with note_on/off, ADSR envelopes, LPF, and hardcoded DOOM melody events. Proved loader works in isolation (260/260 hits, non-zero render). Enabled iterative debug cycle: segfault → distortion → clicks → noise."
position: 5120
---
### 2026-05-18 — Additional tools added

Three new diagnostics written this session:
- `tools/test_zone_match.c` — prints zone/sample mapping per program+note. Revealed all zones had keyRange=[0,127] (zone[0] always wins) before fixes.
- `tools/test_pgen_dump.c` — dumps raw pgen records. Revealed alternating SAMPLE_ID + KEY_RANGE pairs with single-note keyRange values.
- `tools/test_full_scan.c` / `tools/test_chain.c` / `tools/test_igen_full.c` — full structure scans showing pdta subchunk sizes, op code distributions, and instrument→sample chain topology.
- `tools/dump_sample.c` — dumps SF2 samples to WAV for verification. Proved shdr start/end are sample counts (not byte offsets).
- `tools/play_e1m2.cpp` — standalone tool: extracts D_E1M2 MUS from DOOM.WAD, converts to MIDI via mus2midi, renders through SF2 samples to /tmp/e1m2_sf2.wav, plays via afplay.