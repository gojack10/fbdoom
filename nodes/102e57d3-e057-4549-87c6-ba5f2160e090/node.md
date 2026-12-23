---
id: "102e57d3-e057-4549-87c6-ba5f2160e090"
name: "sf2_free() double-free"
micro_summary: "Crash during cleanup: fallback sharing made multiple programs point to same zone array. Fixed with unique-pointer tracking in free loop."
status: "discarded"
see_also: []
scope: "Fallback sharing in per-preset zone code made multiple programs point to the same zone array. Old free logic freed first occurrence (prog=0) and set to NULL, then couldn't detect duplicates for prog=1. Found via crash during cleanup. Fixed with unique-pointer tracking before freeing."
discard_reason: "Bug discovered and fixed during zone-array refactor. Fallback sharing made multiple programs point to same zone array. Fixed with unique-pointer tracking in free loop. Not a structural issue."
position: 5120
---
