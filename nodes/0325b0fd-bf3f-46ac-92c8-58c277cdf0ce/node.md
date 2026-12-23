---
id: "0325b0fd-bf3f-46ac-92c8-58c277cdf0ce"
name: "Gain staging 2.0 vs 0.5"
micro_summary: "Gain 2.0→0.5 matched test_scale. Still distorted at low gain. Not a clipping issue."
status: "discarded"
see_also: []
scope: "render_e1m2.c used MUSIC_MASTER_GAIN=2.0 while test_scale uses per-note gain of 0.5. With polyphonic voices summing, 2.0x pushes more signal into soft-clip, potentially causing harsh saturation."
discard_reason: "Gain reduction to 0.5 didn't help. Distortion persists at low gain. Not a clipping issue."
position: 5120
---
Changed gain from 2.0 to 0.5 (matching test_scale). Still distorted — not a gain/clipping issue. The distortion persists at low gain levels, ruling out soft-clip saturation as the cause.