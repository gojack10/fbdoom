---
id: "bc06a53a-f9bb-42ca-9cc7-361a9019043c"
name: "master_gain 1.0"
micro_summary: "master_gain 1.0 — regime-orthogonal sibling: old 0.5 fix was for pre-slider regime, 1.0 addresses new regime"
status: "resolved"
see_also: []
scope: "Regime-orthogonal sibling of [[master_gain too low after music?|58173fe5-2119-4f60-834d-5f2f840e78f8]]. Old 0.5 fix was correct for pre-slider regime. With sliders working, 1.0 is needed."
position: 5120
---
## Root Cause

The previous fix (master_gain 0.25→0.5) was correct for its regime: volume sliders didn't propagate to the mixer, so 0.5 provided a safe baseline. With volume sliders now working end-to-end, the 0.5 gain unnecessarily caps output to -6dB.

## Fix

master_gain 0.5 → 1.0. The soft-clipper handles any peaks from SFX+music summing at full gain. This is a regime-orthogonal change — the old 0.5 fix stays resolved for its original regime (pre-slider), while 1.0 addresses the new regime (sliders working).