---
id: "cffce2b2-35d2-44d0-8874-cf250d007e4c"
name: "Python sf2_parser.py ground truth"
micro_summary: "Python parser uses 76-byte shdr stride — wrong for SC-55's 46-byte records. Gives garbage sample headers."
status: "discarded"
see_also: []
scope: "Attempted to use tools/sf2_parser.py as ground truth for SC-55.SF2 structure. Python parser uses 76-byte shdr stride (standard SF2), but SC-55 uses 46-byte stride."
discard_reason: "Python parser uses 76-byte shdr stride (standard SF2) — wrong for SC-55's 46-byte records. Gave garbage sample headers. Not usable as ground truth source."
position: 4096
---
