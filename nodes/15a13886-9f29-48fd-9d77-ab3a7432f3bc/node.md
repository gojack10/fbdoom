---
id: "15a13886-9f29-48fd-9d77-ab3a7432f3bc"
name: "R_CheckBBox distance rejection = rendering artifact"
micro_summary: "Commits c3a53b0 (Manhattan dist &gt;131072) and f2a8097 (threshold 65536) add early rejection in R_CheckBBox, skipping distant objects. Leaves view pixels unwritten → old content accumulates → ghost/duplicate sprites."
status: "resolved"
see_also: []
scope: "Commits c3a53b0 (Manhattan dist &gt;131072) and f2a8097 (threshold 65536) add early rejection in R_CheckBBox, skipping distant objects. Leaves view pixels unwritten → old content accumulates → ghost/duplicate sprites."
position: 9216
---
Binary search to find rendering culprit:
1. ab621d4 (pre-optimizations) → rendering perfect ✓
2. android-doom (with -O2 + R_CheckBBox) → everything duplicated ✗
3. ab621d4 + cherry-pick -O2 only → rendering perfect ✓
4. Conclusion: R_CheckBBox distance rejection is the culprit, not -O2

Root cause: R_CheckBBox skips objects beyond distance threshold. Doom doesn't render walls/floors/sprites in skipped regions. View pixels stay unwritten → old content from previous frames persists → ghost/duplicate sprites everywhere, especially when standing still.

Fix: revert/remove commits c3a53b0 and f2a8097. -O2 flag alone is fine.

ruled_out: -O2 compiler flag causes rendering bug (confirmed it doesn't by cherry-pick test).