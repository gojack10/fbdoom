---
id: "efaed997-9dde-48fa-b40b-a9855b4be3ec"
name: "FluidSynth integration"
micro_summary: "FluidSynth + SC-55.SF2 integration. Works on Mac and Android. PCM pre-render uses polyphony=128. Real-time DSP cap of 32 is obsolete — pre-render eliminates per-tick FluidSynth overhead."
status: "in_progress"
see_also: []
scope: "Link libfluidsynth into fbdoom Android build, replace custom renderer entirely. Pros: proven correct on Mac (FluidSynth + SC-55.SF2 sounds perfect), full SF2 spec support. Cons: larger binary size (~1.1M vs ~500K) and C++ dependency (solved via static libc++ + bionic compat stubs). NDK compilation works on API 21 toolchain. Read children for Android runtime diagnosis."
warnings: "Polyphony=32 cap was for real-time DSP which is now replaced by PCM pre-render. For pre-render, use polyphony=128 for full quality. Monitor voice count for denser songs (E1M1 uses 25-29)."
position: 2048
---
## FluidSynth Integration — RESOLVED ✓ (Mac only)

**Status:** DOOM runs with FluidSynth music on Mac. Android: voices activate but render returns 0 samples (C++17/NDK incompatibility). Read children for diagnosis details.

### What was done
1. Cloned FluidSynth 2.5.4 source, extracted core synthesis files (no backends)
2. Created `lib/c_compat.c` — stubs for ~50 C library symbols not exported from bionic libc on Android API 17
3. Patched `fluid_sys_cpp11.cpp` — added `extern "C"` to all public function definitions
4. Patched `fluid_audio_convert.cpp` — replaced `rand()` with inline LCG
5. Rewrote `i_android_music.c` — replaced custom renderer with FluidSynth API
6. Android link: `-nostdlib++` + static `libc++_static.a` + `libc++abi.a`

### Verified working (Mac)
- SC-55.SF2 loads (id=1) via fluid_synth_sfload
- MUS→MIDI conversion correct (same mus2midi code)
- MIDI events feed to FluidSynth: noteon/noteoff/program_change/cc
- Audio renders via fluid_synth_write_float → mixed into SFX buffer

### Binary size
- doom: 1.1M stripped (was ~500K without FluidSynth)
- doom_mac: 1.5M (mac build works)

### WHY it works (Mac)
FluidSynth's rendering code is pure math — same SC-55.SF2 + same MIDI events = identical output on Mac. Ground truth verified against GZDoom.

---

### 2026-05-20 23:14 UTC

### 2026-05-20 23:14 UTC

## 2026-05-20 — Android render-zero root cause corrected

The previous hypothesis ("C++17/NDK incompatibility") was WRONG. Root cause was a return-value handling bug: `fluid_synth_write_float` returns `FLUID_OK` (0) on success, integration code treated 0 as "zero samples rendered." Fixed in this session.

**Current Android status:** Music renders audibly with correct SoundFont timbres, but FluidSynth DSP is too slow on ARMv7a (1GHz Cortex-A8) — game lags severely. Performance tracked at [FluidSynth slow on ARMv7a](../741063c0-1da9-4b99-9901-46b38bbb417e/node.md).

Read the Device audio diagnosis child for the full diagnosis chain.