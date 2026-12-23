---
id: "58e698d1-28b1-4bbd-acad-1d207545d099"
name: "C++ AudioTrack via libmedia.so"
micro_summary: "Can we cross-compile a thin C++ wrapper linking against libmedia.so to call android::AudioTrack from doom's C code?"
status: "discarded"
see_also: []
scope: "Can we cross-compile a thin C++ wrapper linking against libmedia.so to call android::AudioTrack from doom's C code?"
warnings: "AudioTrack callback signature is void(*)(int, void*, void*) — 3 params, not 2. Wrong signature produces wrong mangled name and dlopen/link fails. The third void* is the callback's user data, distinct from the track's user data param."
discard_reason: "C++ AudioTrack works in standalone test binaries but doom's process context poisons audio persistently through fork+exec — even after exec replaces address space and closes all fds. Process attributes (scheduler/priority/cgroup) ruled out identical. The remaining gap is a kernel/ROM-level phenomenon (ALSA HAL bug, audioflinger standby not waking, kernel namespace state) not fixable from user-space C++ without kernel debugging. Abandoning in favor of Java AudioTrack which bypasses the entire linker/crash/process-context problem via the intended Android API — the same path Samsung's own apps use on this ROM."
position: 2048
---
Working pattern: compile audioflinger_wrapper.cpp as shared library, deploy to device alongside doom binary, dlopen from C code.

Build command:
clang++ -shared -fPIC -std=c++03 -stdlib=libstdc++ -fno-exceptions \
  -target armv7a-linux-androideabi21 \
  -Wl,--allow-shlib-undefined,-rpath,/system/lib \
  -L/tmp -lmedia -lutils -lbinder \
  -o libaudiowrapper.so audioflinger_wrapper.cpp

Requires device libmedia.so pulled to build host (NDK r29 doesn't ship libmedia — it's a framework library).

C API exposed via extern "C":
- audio_init(sample_rate, bits_per_sample) → 0 on success
- audio_write(buffer, size) → bytes written
- audio_stop() → stops playback
- audio_shutdown() → stops, no delete (allocator mismatch)

Deploy: scp libaudiowrapper.so to /data/local/bin/, dlopen from doom at runtime.