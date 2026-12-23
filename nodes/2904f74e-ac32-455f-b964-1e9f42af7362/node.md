---
id: "2904f74e-ac32-455f-b964-1e9f42af7362"
name: "Zero note-offs per-channel replacement"
micro_summary: "DOOM MUS has zero note-offs. Added per-channel replacement. Still distorted. Notes don't accumulate but audio still wrong."
status: "discarded"
see_also: []
scope: "DOOM MUS has ZERO explicit note-off events (4072 note-ons, 0 note-offs). DOOM relies on implicit note termination: new note on same channel replaces old one, plus CC7 volume gating for note shaping."
discard_reason: "Per-channel replacement prevents note accumulation but E1M2 still distorted. Not sufficient."
position: 3072
---
Added per-channel note replacement in note_on(): when new note arrives on a channel, trigger release on the old note. Still distorted. Notes no longer accumulate forever but audio still wrong. The MUS format uses implicit termination, not explicit MIDI note-offs.