---
id: "c19d308b-fe27-4218-aef8-0360d800cd10"
name: "No ADSR + vel=0 note-off + ch9 protected"
micro_summary: "Combine H1 (no ADSR) with vel=0 note-off handling and ch9 PGM protection. Skip ch9 PGM=0 at tick 370, keep prog 73."
status: "discarded"
see_also: []
scope: "Combine H1 (no ADSR) with vel=0 note-off handling and ch9 PGM protection. Skip ch9 PGM=0 at tick 370, keep prog 73."
discard_reason: "Closest custom renderer result but still not perfect. FluidSynth ground truth proved entire renderer is the problem — not just specific bugs."
position: 1024
---
Combined H1's ADSR fix with vel=0 note-off handling and ch9 PGM protection (skip PGM=0 at tick 370, keep prog 73).

Result: CLOSEST TO DOOM. User HEARD E1M2 — bass perfect, structure correct. Remaining issues: (1) high-pitched wrong instrument on ch9 even with prog 73, (2) some instrument inconsistency on other channels.

Why discarded: H3 was the best custom renderer result but still not perfect. The FluidSynth ground truth probe proved the entire custom renderer is the problem — not just specific bugs. H3's fixes were correct but insufficient because the renderer's fundamental approximation (hardcoded ADSR/LPF tables) can never match FluidSynth's full SF2 spec implementation.