---
id: "1e6fedb4-c539-41ef-a989-d5054c4a68a1"
name: "Single-note rendering pipeline verified"
micro_summary: "Scale test on 7 instruments — 6 beautiful. Proves all pipeline stages (pitch, interpolation, looping, ADSR, LPF, mix) work correctly. Bug is in zone→sample mapping, not rendering."
status: "resolved"
see_also: []
scope: "test_scale.c proved single-note rendering is correct: pitch calc, interpolation, looping, ADSR, LPF, soft-clip. 6/7 instruments sounded beautiful. Narrows the search space to zone→sample mapping."
position: 13312
---
## 2026-05-19 — Verdict: Rendering pipeline correct

test_scale.c played C-D-E-F-G-A-B-C scale up and down on 7 instruments (Piano, Bass, Synth Bass, Violin, Strings, Synth Brass, Square Lead). Output was rendered to /tmp/scale_test.wav.

Result: 6/7 instruments produced beautiful audio. Only Piano (prog 1) was buzzy — because it has only one zone with SAMPLE[372](key=109) via OP41(1), so all 88 piano notes pitch-shift from key=109 by -49 semitones. That's a zone content problem, not a rendering bug.

This proves: sample data loaded correctly, pitch calculation works, linear interpolation works, ADSR envelope works, LPF works, soft-clip works, WAV output works. The corruption in render_e1m2 was NOT in any of these stages.