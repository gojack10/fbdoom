---
id: "40f3f43d-a804-4b68-ba42-7ae85e2e34f4"
name: "SF2 all bank-0 presets verified"
micro_summary: "All 127 bank-0 presets exist. Earlier dump showing only progs 53+ was a tool bug (prog-0 tracking in phdr loop). Full preset list verified: prog 1=\"Piano 2\" through prog 127."
status: "resolved"
see_also: []
scope: "dump_banks.c revealed all 127 GM bank-0 presets exist with correct names, bag indices, and bag lengths. Earlier dump_sf2.c only showed progs 53+ due to prog-0 tracking bug. This node records the truth for future agents."
position: 12288
---
## 2026-05-19 — All bank 0 presets confirmed

Earlier session tools (dump_sf2.c) showed only programs 53-127 having zones. This was ALARMING — suggested the SC-55 had no presets for piano, bass, brass, etc.

dump_banks.c fixed the tracking bug: the phdr loop used `!presets[pn].bag_len` as a "not yet seen" check, but prog 0 has bag_len=0 legitimately. Fixed with a separate seen[] array.

Confirmed: ALL 127 bank-0 presets exist with correct names, bag indices, and bag lengths:
- Prog 0: bag_len=0 (empty, no zones — correctly skipped)
- Prog 1: "Piano 2" (bag=2, len=2)
- Prog 32: "Acoustic Bs." (bag=66, len=66)
- Prog 38: "Synth Bass 1" (bag=78, len=78)
- Prog 63: "Synth Brass2" (bag=133, len=133)
- ...through prog 127

This means the zone mapping fix (OP41) should give correct samples for ALL GM programs, not just progs 53+.