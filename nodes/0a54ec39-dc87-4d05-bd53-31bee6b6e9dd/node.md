---
id: "0a54ec39-dc87-4d05-bd53-31bee6b6e9dd"
name: "Channel 9 defaults to program 0"
micro_summary: "ch9 (60% of notes) defaulted to prog 0 (garbage piano). Assigned prog 73. Bass better, rest horrible, goes silent."
status: "discarded"
see_also: []
scope: "MUS channel 15 maps to MIDI channel 9. MUS header has NumChans=5 so ch15 has no instrument assignment. Channel 9 defaults to program 0 — a single-zone piano using sample 372 (21ms at orig_key=C6) stretched across all 128 notes. 2464/4072 notes use this channel (60%)."
discard_reason: "Partial fix — bass improved but rest still horrible, audio goes silent after seconds. Not root cause."
position: 4096
---
Assigned prog 73 (Square Lead) to channel 9. Bass improved but rest still horrible, and audio goes silent after a few seconds. Partial fix — ch9 was definitely wrong but not the only problem. The silence is a new symptom suggesting voices are being killed permanently somewhere.