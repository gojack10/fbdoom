---
id: "d8497349-72b7-468d-9bb4-972accc078f0"
name: "Allocator mismatch"
micro_summary: "Why does deleting the AudioTrack object crash at 0xdeadbaad during teardown?"
status: "resolved"
see_also: []
scope: "Why does deleting the AudioTrack object crash at 0xdeadbaad during teardown?"
position: 1024
---
Crash at 0xdeadbaad (intentional abort address) in audio_shutdown → delete g_track → ~AudioTrack() → free() → dlfree.

Root cause: NDK r29 clang++ compiled with -stdlib=libstdc++ uses a different heap allocator than the device's bionic libc. The AudioTrack object was allocated via NDK's new() operator which uses NDK libstdc++'s malloc, but the destructor calls device bionic's free() via libmedia.so's internal cleanup. Cross-allocator free corrupts the heap.

Fix: never delete AudioTrack objects or dlclose the wrapper .so. Call audio_stop() and let process exit reclaim memory. Confirmed: process exits cleanly (SIGSEGV from runtime cleanup, init reaps it).