---
id: "12f7381e-255c-4ec4-80df-185104990b70"
name: "Probe A: Library symbol sweep"
micro_summary: "Inventory audio/media .sos and sweep for C-callable Track creation symbols."
status: "resolved"
see_also: []
scope: "Inventory audio/media .sos and sweep for C-callable Track creation symbols."
position: 1024
---
Swept /system/lib for audio/media libraries. Found: libaudioflinger.so (server-side AudioMixer internals), libaudioutils.so (create_resampler, echo_reference), libmedia.so (full android::AudioTrack class with write, start, stop, initCheck, constructors), libmedia_jni.so (MediaPlayer/MediaCodec/MediaExtractor JNI only — no AudioTrack), libmedia_native.so (empty strings), libmediaplayerservice.so.

Key finding: libmedia.so exports the complete AudioTrack C++ class including:
- write(const void*, unsigned int) — _ZN7android10AudioTrack5writeEPKvj
- start(), stop(), pause(), flush()
- initCheck() — _ZNK7android10AudioTrack9initCheckEv
- Multiple constructor overloads including the simpler C1Eijiiij variant

nm not available on device, used strings to extract mangled names.