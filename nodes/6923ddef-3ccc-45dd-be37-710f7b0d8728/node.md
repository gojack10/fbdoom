---
id: "6923ddef-3ccc-45dd-be37-710f7b0d8728"
name: "Per-preset zone parsing"
micro_summary: "Per-preset zones verified working (different samples per instrument, 12.7% RMS delta) but E1M2 timbres still wrong. Something deeper is wrong."
status: "discarded"
see_also: []
scope: "Rewrote sf2_loader.c zone building from global pgen pairing to per-preset pbag→pgen zone parsing. Each preset now gets its own sample assignments. Verified different programs use different samples (Piano→372, Bass→338, Violin→294). WAVs differ by 12.7% RMS. But E1M2 playback still has wrong timbres — fix was correct but insufficient."
discard_reason: "Fix was correct (per-preset zones give different samples per instrument, 12.7% RMS delta verified) but E1M2 still had wrong timbres. Root cause was nearest-orig_key note assignment within zones — resolved by OP41 child."
position: 8192
---

### 2026-05-19 — OP41-based note assignment (child node)

The per-preset zone parsing was CORRECT code — it gives different sample pools per program. Wrong timbres were caused by nearest-orig_key note assignment WITHIN those zones. The resolution is in the child node: SC-55 uses op=41 as per-zone direct MIDI note number, not a key range. Fix applied but pending audio verification.

This node remains discarded (per-preset alone didn't solve the problem). The root cause fix is in the child node.
