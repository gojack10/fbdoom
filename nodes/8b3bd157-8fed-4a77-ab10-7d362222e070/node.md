---
id: "8b3bd157-8fed-4a77-ab10-7d362222e070"
name: "Button-mask + missed-counter approach"
micro_summary: "Third approach. Drop per-finger tracking entirely; per frame, compute a bitmask of which buttons have any finger on them. Compare to last frame, press/release the diff. To survive alternating-finger frames, age each button: only release after N consecutive frames absent. Failed because alternating fingers cause the missed-counter for each button to grow simultaneously — both buttons time out together, and tightening the threshold to fix one finger lift breaks multi-finger…"
status: "discarded"
see_also: []
scope: "Third approach. Drop per-finger tracking entirely; per frame, compute a bitmask of which buttons have any finger on them. Compare to last frame, press/release the diff. To survive alternating-finger frames, age each button: only release after N consecutive frames absent. Failed because alternating fingers cause the missed-counter for each button to grow simultaneously — both buttons time out together, and tightening the threshold to fix one finger lift breaks multi-finger hold."
discard_reason: "Alternating fingers cause each button's missed-counter to grow in lockstep — both buttons time out together. Tightening the threshold (3→2 frames) restores single-finger lift detection but re-breaks multi-finger hold. No single threshold satisfies both requirements."
position: 3072
---
