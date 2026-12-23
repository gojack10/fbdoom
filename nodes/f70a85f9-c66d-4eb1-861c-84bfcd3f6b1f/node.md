---
id: "f70a85f9-c66d-4eb1-861c-84bfcd3f6b1f"
name: "RefBase crash regression"
micro_summary: "Why did doom crash at startup after rebuilding with the ENOBUFS fix?"
status: "resolved"
see_also: []
scope: "Why did doom crash at startup after rebuilding with the ENOBUFS fix?"
position: 3072
---
After rebuilding doom + libaudiowrapper.so, doom crashed at startup with SEGV at RefBase::RefBase()+9 → AudioTrack::AudioTrack()+18 → audio_init+140.

Root cause: Gingerbread bionic malloc returns corrupted addresses after doom's ~28MB of WAD/zone/texture pre-allocations. operator new calls malloc, gets a pointer near the end of an mmap region, AudioTrack constructor writes beyond the mapping → SEGV_MAPERR (not SEGV_ACCERR as previously thought).

Fix: placement new with a static buffer (char g_track_mem[512]) in libaudiowrapper.so's BSS. This bypasses operator new entirely. The RTLD_GLOBAL preloading of libutils.so is still needed as a precondition (shares the preloaded libutils instance with libaudiowrapper.so's DT_NEEDED resolution).

Additionally: do NOT preload libstagefright_foundation.so (causes SIGFPE in AudioTrack constructor) or libmedia.so (vtable ABI mismatch between NDK-compiled wrapper and device libmedia → AudioTrack::start()+15 crash). Let libaudiowrapper.so's DT_NEEDED resolve these implicitly.

Working sequence:
```
dlopen(\"libutils.so\", RTLD_NOW | RTLD_GLOBAL);
dlopen(\"/data/local/bin/libaudiowrapper.so\", RTLD_NOW);
```

Wrapper build (placement new requires <new> header):
```
armv7a-linux-androideabi21-clang++ -shared -fPIC -std=c++03 \\
  -stdlib=libstdc++ -fno-exceptions \\
  --target=armv7a-linux-androideabi21 \\
  -I$NDK_STLPORT/include \\
  -Wl,--allow-shlib-undefined,-rpath,/system/lib \\
  -L/tmp -lmedia -lutils -lbinder \\
  -o libaudiowrapper.so audioflinger_wrapper.cpp
```

See [Bionic malloc corruption](../5a22ebd9-1972-49fa-9f3a-14fc8960fc62/node.md) for probe evidence (20MB pre-allocation threshold, crash pattern, placement new fix).