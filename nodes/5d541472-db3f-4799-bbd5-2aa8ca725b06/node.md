---
id: "5d541472-db3f-4799-bbd5-2aa8ca725b06"
name: "Sample pitch-shifting"
micro_summary: "RESOLVED: orig_key read from wrong shdr offset. Loader read byte 44 (all 1s for all 683 samples). Actual orig_key at byte 40 (MIDI notes 40-122, 62 unique values). Old pitch formula freq/sample_rate (ignoring orig_key) was off by 3694x. Fixed: read from offset 40, formula 2^((note-orig_key)/12)."
status: "in_progress"
see_also: []
scope: "RESOLVED: orig_key read from wrong shdr offset. Loader read byte 44 (all 1s for all 683 samples). Actual orig_key at byte 40 (MIDI notes 40-122, 62 unique values). Old pitch formula freq/sample_rate (ignoring orig_key) was off by 3694x. Fixed: read from offset 40, formula 2^((note-orig_key)/12)."
warnings: "Migration review: cloud status resolved had no authored content; original status remains in source history."
position: 1024
---
