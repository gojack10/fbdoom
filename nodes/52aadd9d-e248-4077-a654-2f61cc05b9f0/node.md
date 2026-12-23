---
id: "52aadd9d-e248-4077-a654-2f61cc05b9f0"
name: "FluidSynth C++ render zero on Android?"
micro_summary: "RESOLVED: render-zero was a return-value handling bug (FLUID_OK=0 treated as sample count), not C++/NDK incompatibility. Music now renders audibly. Performance is a separate problem — see sibling FluidSynth slow on ARMv7a."
status: "in_progress"
see_also: []
scope: "Why fluid_synth_write_float and fluid_synth_process both return 0 samples on Android despite active voices. Corrected: root cause was return-value handling bug (FLUID_OK=0 treated as sample count), not C++/NDK incompatibility."
position: 3072
---
## Boundary Mapped

Both `fluid_synth_write_float()` and `fluid_synth_process()` return 0 samples on Android despite:
- Active voices confirmed: 15 (via `fluid_synth_get_active_voice_count`)
- Notes dispatched correctly (noteon events logged for first 50 ticks)
- SoundFont loads successfully (SC-55.SF2, id=1)
- Synth creates without error
- Gain set to 0.5

**Root cause**: FluidSynth 2.5.4 compiled with `-std=c++17` but linked against NDK `libc++_static.a`. The DSP rendering code (`fluid_rvoice_dsp.cpp`) uses C++17 features that fail silently on Android NDK ARMv7a. Voice management (C code) works; audio rendering (C++ DSP) returns 0.

**Side effect**: no-sleep mixer thread + FluidSynth render calls = CPU hog → game feels laggy. Each `fluid_synth_process()` call takes measurable time even when returning 0.

**Status**: Boundary mapped (C++17/NDK incompatibility). No solution yet — probes pending as children.

---

### 2026-05-20 23:13 UTC

## 2026-05-20 — Root cause corrected: NOT a C++/NDK issue

The previous boundary mapping ("C++17/NDK incompatibility") was WRONG. After deep code audit:

### Actual root cause
`fluid_synth_write_float()` returns `FLUID_OK` (0) on success, but the integration code in `i_android_music.c` treated the return value as a sample count. `rendered = 0` meant "zero samples processed" even though FluidSynth had written all `buf_size` samples to the output buffers. The mixing loop `for (int i = 0; i < rendered ...)` never executed.

### Proof
- Building with `-std=c++14` (same result — still 0)
- Building with `-std=c++17` (same result — still 0)
- Tracing `fluid_synth_render_blocks` → `fluid_rvoice_mixer_render` → always returns `blockcount` unchanged
- The real issue: `FLUID_OK = 0`, not a sample count

### Fix applied
```c
int ret = fluid_synth_write_float(synth, buf_size, ...);
int rendered = (ret == FLUID_OK) ? buf_size : 0;
```

### Result after fix
- Music flows: `rendered=315 max_sample=3768` with 13 active voices
- SoundFont timbres audible and correct (user confirmed)
- **New problem**: FluidSynth DSP is too slow on ARMv7a — game lags severely
- See sibling [FluidSynth slow on ARMv7a](../741063c0-1da9-4b99-9901-46b38bbb417e/node.md)

### Children resolved/discarded
The three not_examined children are now resolved or discarded — the C++17/NDK hypothesis that motivated them was disproven. Read children for individual discard reasons.