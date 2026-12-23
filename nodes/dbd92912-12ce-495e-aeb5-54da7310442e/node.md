---
id: "dbd92912-12ce-495e-aeb5-54da7310442e"
name: "MUS→MIDI Conversion Alignment"
micro_summary: "mus2midi.cpp aligned with GZDoom's midisource_mus.cpp. Three differences found and fixed: MUS_CTRLCHANGE handling (dropped t>=10 controller changes), MUS_SYSEVENT handling (filtered most events), MUS_NOTEOFF note masking."
status: "resolved"
see_also: []
scope: "mus2midi.cpp aligned with GZDoom's midisource_mus.cpp. Three differences found and fixed: MUS_CTRLCHANGE handling (dropped t>=10 controller changes), MUS_SYSEVENT handling (filtered most events), MUS_NOTEOFF note masking."
position: 1024
---
## 2026-05-22 — mus2midi.cpp aligned with GZDoom

Three differences between our mus2midi.cpp and GZDoom's midisource_mus.cpp, all fixed:

1. **MUS_CTRLCHANGE**: Our code only handled t < 10 controller changes. GZDoom handles ALL t > 0. Fixed: removed the `t < 10` guard, now processes all controller changes through CtrlTranslate table.

2. **MUS_SYSEVENT**: Our code dropped t < 10 and t > 14 sysevents. GZDoom handles ALL sysevents unconditionally. Fixed: removed the filter, now always processes sysevents as MIDI_CTRLCHANGE.

3. **MUS_NOTEOFF**: Our code masked note with `t & 127`. GZDoom uses raw `t`. Fixed: removed mask — note-off note value is now correct.

These fixes ensure the MIDI output from our MUS→MIDI conversion matches GZDoom's output exactly.