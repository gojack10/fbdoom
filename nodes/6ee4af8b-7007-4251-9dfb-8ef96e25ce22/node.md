---
id: "6ee4af8b-7007-4251-9dfb-8ef96e25ce22"
name: "Per-instrument sample mapping"
micro_summary: "SC-55's pgen op=0x30 values may be instrument indices (not sample IDs). Need to trace preset→instrument→sample chain through inst/ibag/igen. SC-55 has 186 instruments, 683 samples — per-instrument mapping is what distinguishes bass from piano. Without it, all programs share the same 130-note global zone table."
status: "resolved"
see_also: []
scope: "SC-55's pgen op=0x30 values may be instrument indices (not sample IDs). Need to trace preset→instrument→sample chain through inst/ibag/igen. SC-55 has 186 instruments, 683 samples — per-instrument mapping is what distinguishes bass from piano. Without it, all programs share the same 130-note global zone table."
position: 2048
---
## Resolved: pgen op=0x30 = direct sample index

Wrote test_per_preset.c and test_inst_chain.c to determine if pgen op=0x30 values are sample indices or instrument indices.

**Findings:**
- 95 unique op=0x30 values. 89 are in sample range (0-682), 5 overlap with instrument range, 1 is out of range.
- No pgen INSTRUMENT (0x28) refs exist at all — SC-55 does NOT use the standard preset→instrument→sample chain.
- pgen op=0x30 IS the sample index, not an instrument index.
- The instrument layer (inst/ibag/igen) has only 1 SAMPLE_ID (0x1F) record across 21768 records — it's an ADSR/tuning layer, not a sample-mapping layer.

**Key insight**: SC-55 uses a flat preset→sample mapping. Each preset's pbag zones point directly to samples via op=0x30. The per-preset zone parsing fix was correct but insufficient at the time — output changed (12.7% RMS delta) but timbres still wrong. (Root cause later identified as nearest-orig_key note assignment within zones; fixed via OP41-based direct mapping.)