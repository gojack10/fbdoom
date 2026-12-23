---
id: "1a043094-6bd8-4011-8e96-b67423c14e6c"
name: "ADSR/LPF tuning for real SC-55 samples"
micro_summary: "Current ADSR and LPF coefficients were designed for additive-synthesis wavetables, not acoustic SC-55 samples. LPF cutoff range 0.15-0.6 is extremely dark (one-pole filter almost closes). Need to test: disable LPF entirely, flatten ADSR to pass-through, compare output. Orthogonal to sample-mapping issue."
status: "resolved"
see_also: []
scope: "Current ADSR and LPF coefficients were designed for additive-synthesis wavetables, not acoustic SC-55 samples. LPF cutoff range 0.15-0.6 is extremely dark (one-pole filter almost closes). Need to test: disable LPF entirely, flatten ADSR to pass-through, compare output. Orthogonal to sample-mapping issue."
position: 1024
---
## Resolved: Not the root cause of wrong timbres

Generated three WAV comparisons using play_compare.cpp:
1. Per-preset zones + default LPF (0.15-0.6) + normal ADSR
2. Per-preset zones + LPF disabled (cutoff=1.0) + normal ADSR
3. Per-preset zones + LPF disabled + flat ADSR

**Findings:**
- LPF has zero measurable effect: RMS identical at 26176 for both default-LPF and LPF-off renders.
- Flat ADSR produces only 3% RMS delta (26176 → 27044) — slightly hotter output.
- The one-pole filter coefficients don't measurably affect output in this context.

**Conclusion**: ADSR/LPF tuning is not the root cause of wrong timbres. Focus should be on sample data integrity rather than envelope/filter shaping.