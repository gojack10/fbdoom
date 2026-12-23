---
id: "a5947a6a-7d86-4354-bf6b-84867bf1e85c"
name: "Robust AudioTrack enobufs handling"
micro_summary: "Add EAGAIN retry logic in mixer write path instead of counting enobufs silently. When AudioTrack stalls (memory pressure), skip the batch and retry next cycle. Current behavior: accumulates enobufs until audio dies permanently."
status: "not_examined"
see_also: []
scope: "Add EAGAIN retry logic in mixer write path instead of counting enobufs silently. When AudioTrack stalls (memory pressure), skip the batch and retry next cycle. Current behavior: accumulates enobufs until audio dies permanently."
position: 3072
---
