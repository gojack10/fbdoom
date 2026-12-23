---
id: "7e94360a-a9c1-440c-b572-d706ec19a3d3"
name: "Build FluidSynth via NDK CMake?"
micro_summary: "Use NDK CMake toolchain instead of hand-rolled Makefile; CMake handles libc++ linking and ABI correctly"
status: "discarded"
see_also: []
scope: "Can building FluidSynth via NDK CMake toolchain (instead of hand-rolled Makefile) fix the render-zero bug? CMake handles libc++ linking and ABI correctly."
discard_reason: "Not attempted. The render-zero root cause was a return-value handling bug (FLUID_OK=0 treated as sample count). Not a build/linking issue."
position: 5120
---
## Probe

Replace hand-rolled Makefile compilation of FluidSynth with NDK CMake toolchain:
```
cmake -DCMAKE_TOOLCHAIN_FILE=$NDK/build/cmake/android.toolchain.cmake \
      -DCMAKE_ANDROID_ARCH_ABI=armeabi-v7a \
      -DCMAKE_ANDROID_API=21 \
      -S fluidsynth -B build/fluidsynth-cmake
```

## Rationale

Our current Makefile compiles FluidSynth files individually with clang, linking manually against libc++_static.a. This is error-prone and may miss subtle ABI/linking issues. CMake handles libc++ linking, STL selection, and ABI correctly — it's the officially supported NDK build method.

## Risk

More work: need to create CMakeLists.txt or adapt FluidSynth's existing one. May need to patch FluidSynth's CMake config for our minimal build (no audio drivers, no MIDI drivers).

## Cost

1-2 hours to set up CMake integration. But most likely to produce a working binary if the issue is build-related.