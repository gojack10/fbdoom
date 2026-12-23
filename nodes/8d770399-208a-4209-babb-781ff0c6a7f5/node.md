---
id: "8d770399-208a-4209-babb-781ff0c6a7f5"
name: "MUS header instrument assignments unused"
micro_summary: "MUS header has per-channel instrument table that convertToMidi ignores. Ch9 has no program change event → defaults to prog 0. DOOM instrument numbers may not equal GM programs."
status: "resolved"
see_also: []
scope: "MUS header contains per-channel instrument table that convertToMidi ignores entirely. Instruments come from MUS score events instead. Channel 9 has no program change event in the score data."
position: 16384
---
MUS header structure: magic(4) + songlen(2) + songstart(2) + numchans(2) + numsec(2) + numinst(2) + instruments[numinst*2 bytes].

E1M2: NumChans=5, NumInstruments=10. First 5 entries are valid instrument numbers: ch0=6, ch1=37, ch2=48, ch3=51, ch4=81. These match the MIDI program changes at tick 0 in the converted MIDI.

Extra entries (5-9): values 136,140,142,146,175 — all >127 (bank bit set?). After stripping 128: 8,12,14,18,47.

convertToMidi ignores this header table entirely. Program changes come from MUS_CTRLCHANGE cmd=0 events in the score data. Channel 9 (MUS ch15) has NO program change event → defaults to program 0.

**Open question:** DOOM instrument numbers vs GM program numbers. We treat them as identical and it works for some instruments (bass). But if DOOM's internal numbering differs from GM, other instruments would be wrong too. No DOOM→GM mapping table found in codebase.