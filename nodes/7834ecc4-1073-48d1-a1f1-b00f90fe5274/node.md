---
id: "7834ecc4-1073-48d1-a1f1-b00f90fe5274"
name: "Recompile FluidSynth with -std=c++11?"
micro_summary: "Recompile FluidSynth with -std=c++11 instead of c++17; NDK libc++ most mature for C++11"
status: "resolved"
see_also: []
scope: "Can FluidSynth 2.5.4 compile and work on Android NDK with -std=c++11 instead of -std=c++17? The NDK libc++ is most mature for C++11."
position: 3072
---
## Probe

Recompile FluidSynth .cpp files with `-std=c++11` instead of `-std=c++17`. Change `FLUID_CPPFLAGS` in Makefile.

## Rationale

NDK libc++ is most mature and well-tested for C++11. FluidSynth 2.5.4 uses C++17 features in gentables (constexpr), but those are compile-time only — the runtime DSP code may work fine with C++11. The C++17 mutex/threading features are the most likely culprit for silent failures on ARMv7a.

## Risk

Gentables constexpr may require C++17. If compilation fails, this probe is dead.

## Cost

One flag change, rebuild, deploy, test. ~15 min.