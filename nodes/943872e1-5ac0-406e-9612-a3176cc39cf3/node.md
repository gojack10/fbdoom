---
id: "943872e1-5ac0-406e-9612-a3176cc39cf3"
name: "Position-match diff approach"
micro_summary: "Second approach. Drop tid as identifier; instead deduplicate fingers per frame by (x, y) position within an 80px tolerance, then diff position-sets across frames to detect down/up. Failed because the driver sends one finger per frame (not all fingers in a single frame), so successive frames contain different single fingers with no overlap — every frame looks like &quot;new finger appeared, old one vanished&quot; even when both fingers are physically down."
status: "discarded"
see_also: []
scope: "Second approach. Drop tid as identifier; instead deduplicate fingers per frame by (x, y) position within an 80px tolerance, then diff position-sets across frames to detect down/up. Failed because the driver sends one finger per frame (not all fingers in a single frame), so successive frames contain different single fingers with no overlap — every frame looks like &quot;new finger appeared, old one vanished&quot; even when both fingers are physically down."
discard_reason: "Driver sends one finger per frame, not all fingers in a single frame. Successive frames contain disjoint single fingers, so position-set diff always sees \"new finger appeared, old one vanished\" even when both are physically held down. No threshold of position tolerance fixes the fundamental per-frame-singleton emission pattern."
position: 2048
---
