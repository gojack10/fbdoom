---
id: "b91e9d71-9b0d-4b46-84ad-f7e836d28b63"
name: "Disable threading in FluidSynth?"
micro_summary: "Patch FluidSynth to use no-op mutex/condvar; eliminates C++ threading layer from DSP path"
status: "discarded"
see_also: []
scope: "Can disabling threading in FluidSynth (no-op mutex/condvar) fix the render-zero bug? We don't need concurrency — render is called directly from mixer thread."
discard_reason: "Not attempted. The render-zero root cause was a return-value handling bug, not a C++ threading issue. This probe was based on an incorrect hypothesis."
position: 4096
---
## Probe

Disable threading in FluidSynth by patching `config.h` and `fluid_sys.h` to use no-op mutex/condvar implementations. We call render functions directly from the mixer thread — no concurrency needed.

## Rationale

The C++ mutex layer (`std::mutex`, `std::lock_guard`) in FluidSynth's DSP code may be the source of silent failures on Android NDK. Eliminating it removes the C++ threading dependency entirely. The DSP can run single-threaded since we control the render call timing.

## Implementation

- Patch `fluidsynth/include/config.h`: undef `HAVE_PTHREAD_H` or add `FLUID_NO_THREAD_SUPPORT`
- Patch `fluid_sys.h`: replace mutex/condvar types with no-op stubs
- Rebuild and test

## Cost

Patch 2-3 files, rebuild, deploy. ~30 min. Combine with c++11 rebuild for best odds.