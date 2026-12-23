---
id: "f2ce9248-0e8d-4c3d-a1f3-0a2354e17187"
name: "shdr field offset ambiguity"
micro_summary: "46-byte stride plausible but start/end at bytes 20/24 vs standard SF2's 16/20. 4-byte shift may cause wrong sample data. Needs raw-byte dump to resolve."
status: "discarded"
see_also: []
scope: "SC-55 uses 46-byte shdr stride (confirmed: stride=76 gives garbage). But start/end fields are at bytes 20/24, not standard SF2's 16/20. The 4-byte shift may cause wrong sample data to be loaded despite correct zone→sample index mapping. Needs investigation by next agent: dump raw shdr bytes for sample 0, compare offset interpretations, verify which byte ranges produce correct sample audio."
discard_reason: "Bytes[16-19] are all zeros across all 683 samples. Current offsets (start@20, end@24) are correct — verified with both Python and C loader extracting identical PCM data. The 4-byte shift theory does not exist; the gap is padding, not a field boundary."
position: 6144
---
