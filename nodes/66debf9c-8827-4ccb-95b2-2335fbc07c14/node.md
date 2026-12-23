---
id: "66debf9c-8827-4ccb-95b2-2335fbc07c14"
name: "State-machine timeout aging approach"
micro_summary: "Fourth approach. Per-button persistent state outside the frame loop, with a last-seen-frame timestamp. Only age (and eventually release) a button when there are OTHER fingers in the frame (so &quot;this finger was skipped&quot;), don't age on empty frames (the whole frame might be delayed). Fundamentally still subject to the same alternating-frame contention: the 5-frame timeout that lets two fingers coexist also adds ~143ms release latency for single-finger play, and…"
status: "discarded"
see_also: []
scope: "Fourth approach. Per-button persistent state outside the frame loop, with a last-seen-frame timestamp. Only age (and eventually release) a button when there are OTHER fingers in the frame (so &quot;this finger was skipped&quot;), don't age on empty frames (the whole frame might be delayed). Fundamentally still subject to the same alternating-frame contention: the 5-frame timeout that lets two fingers coexist also adds ~143ms release latency for single-finger play, and tightening it re-breaks multi-finger. No setting of the timeout/aging parameters resolves both ends."
discard_reason: "Most sophisticated of the four approaches but fundamentally still subject to alternating-frame contention. The ~143ms release latency that lets two fingers coexist is too slow for single-finger play; tightening it re-breaks multi-finger. The driver pathology cannot be papered over by smarter aging logic."
position: 4096
---
