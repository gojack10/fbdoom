---
id: "a1bb3830-8ec2-47c5-97c2-05c2b790a938"
name: "Polyphonic mixing test"
micro_summary: "test_poly.c played bass+lead simultaneous notes (E1M2-style polyphony). Came out corrupted. But test_mono with same notes one-at-a-time also corrupted. Both used same wrong zone mapping. Could not distinguish mixing vs mapping — this probe was a needle-move."
status: "discarded"
see_also: []
scope: "test_poly.c played bass+lead simultaneous notes (E1M2-style polyphony). Came out corrupted. But test_mono with same notes one-at-a-time also corrupted. Both used same wrong zone mapping. Could not distinguish mixing vs mapping — this probe was a needle-move."
discard_reason: "test_poly sounded corrupted but test_mono also did. Both used same wrong zone mapping. Couldn't isolate mixing vs mapping as the variable. Scale test proved rendering pipeline fine — mixing was never the issue."
position: 14336
---
## 2026-05-19 — False lead: polyphonic mixing

test_poly.c played bass (prog 39) + lead (prog 63) simultaneously, plus strings+chord section. User confirmed "corrupted."

But test_mono.c played the SAME notes one at a time with the same render loop — also "corrupted."

Conclusion: the apparent polyphonic mixing test couldn't distinguish mixing bugs from zone mapping bugs. Both tests used the same wrong zone mapping (nearest-orig_key). The probe was lateral and didn't isolate the right variable.

Lesson: establish single-note correctness FIRST before testing polyphony. The scale test proved the rendering pipeline works — the mixing was never the issue.