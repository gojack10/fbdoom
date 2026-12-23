---
id: "a7a116e9-871a-44ef-b4ee-bdab1ceaa6cb"
name: "Instrument chain trace"
micro_summary: "Traced inst/ibag/igen. Only 1 SAMPLE_ID in whole igen. No pgen INSTRUMENT refs. Instrument layer is ADSR/tuning only."
status: "discarded"
see_also: []
scope: "Traced inst/ibag/igen chain to check if pgen op=0x30 values are instrument indices (not sample IDs). Wrote test_inst_chain.c to probe."
discard_reason: "Only 1 SAMPLE_ID in whole igen chunk. No pgen INSTRUMENT (0x28) refs. Instrument layer is ADSR/tuning only — doesn't define per-zone sample mapping. Problem is elsewhere."
position: 7168
---
