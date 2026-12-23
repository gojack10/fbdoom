---
id: "8c2eff99-604d-480a-86cb-638eb8f8761d"
name: "ADSR/LPF removal test"
micro_summary: "ADSR+LPF bypassed entirely. Raw playback still corrupted. Not the cause."
status: "discarded"
see_also: []
scope: "Disabled ADSR envelope and LPF entirely to isolate the corruption cause. Even raw sample playback (no envelope, no filter) produces corrupted output. Root cause is not in the envelope or filter stages."
discard_reason: "ADSR envelope and LPF completely removed from play_e1m2 test harness. Raw sample playback (no envelope, no filter) still produces corrupted output. Root cause is not in the envelope or filter stages."
position: 10240
---
