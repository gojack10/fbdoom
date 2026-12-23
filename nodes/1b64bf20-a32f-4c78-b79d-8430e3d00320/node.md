---
id: "1b64bf20-a32f-4c78-b79d-8430e3d00320"
name: "Per-finger tid struct approach"
micro_summary: "First approach to multitouch. Allocate a struct per active finger keyed by ABS_MT_TRACKING_ID; press button on first-seen tid, release on tid-disappear. Failed because the mxt224_ts driver reuses tracking_id=0 across all fingers — the kernel never assigns distinct IDs, so the &quot;keyed by tid&quot; design has nothing to key on. Discovered via on-screen debug bars showing every finger reporting tid=0."
status: "discarded"
see_also: []
scope: "First approach to multitouch. Allocate a struct per active finger keyed by ABS_MT_TRACKING_ID; press button on first-seen tid, release on tid-disappear. Failed because the mxt224_ts driver reuses tracking_id=0 across all fingers — the kernel never assigns distinct IDs, so the &quot;keyed by tid&quot; design has nothing to key on. Discovered via on-screen debug bars showing every finger reporting tid=0."
discard_reason: "mxt224_ts driver reuses tracking_id=0 across all fingers — the kernel never assigns distinct IDs, so a struct keyed by ABS_MT_TRACKING_ID has nothing to key on. Confirmed via on-screen debug bars showing every finger reporting tid=0."
position: 1024
---
