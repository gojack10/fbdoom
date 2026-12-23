---
id: "7ac817b3-037c-46a3-a177-66ae3beb2909"
name: "Playback confirmed"
micro_summary: "Does test_audiowrapper produce audible sound on the Fascinate?"
status: "resolved"
see_also: []
scope: "Does test_audiowrapper produce audible sound on the Fascinate?"
position: 1024
---
test_audiowrapper ran on device:
- dlopen(/data/local/bin/libaudiowrapper.so) — OK
- audio_init(44100, 16) — returned 0 (initCheck passed)
- audio_write(samples, 88200) — returned 88200 (all 44100 samples x 2 bytes written)
- User confirmed audible 440Hz sine tone

Process exits with SIGSEGV (code 139) from C++ runtime cleanup — allocator mismatch between NDK libstdc++ and device bionic heap. Harmless: init reaps the process, audio already played. Fix: never delete AudioTrack or dlclose the wrapper .so.