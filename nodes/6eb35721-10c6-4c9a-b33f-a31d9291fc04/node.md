---
id: "6eb35721-10c6-4c9a-b33f-a31d9291fc04"
name: "No ADSR, CC7 envelope only"
micro_summary: "Disable ADSR entirely — notes start at eg=1.0, envelope never changes. Per-channel replacement kills old notes directly (active=0). DOOM uses CC7 for envelope shaping, not ADSR."
status: "discarded"
see_also: []
scope: "Disable ADSR entirely — notes start at eg=1.0, envelope never changes. Per-channel replacement kills old notes directly (active=0). DOOM uses CC7 for envelope shaping, not ADSR."
discard_reason: "Intermediate substrate for H3 — ADSR fix correct but insufficient alone. Ch9 PGM=0 still produced garbage audio."
position: 1024
---
Disabled ADSR: eg=1.0 always, es=0 (no envelope change). Per-channel replacement kills old notes directly instead of triggering ADSR release.

Result: SOUNDED BEST SO FAR at that point. Bass became correct, E1M2 structure audible. But ch9 still wrong (PGM=0 garbage sample at tick 370). This was the substrate for H3 which added vel=0 note-off handling and ch9 PGM protection.

Why discarded: H1 was intermediate — substrate for H3, not the final answer. H3 incorporated H1's ADSR fix plus additional fixes for vel=0 and ch9 PGM.