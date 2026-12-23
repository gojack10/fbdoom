---
id: "810db1cd-d34f-45a7-9386-00a3f040c894"
name: "Remove dlclose → start()+15 crash"
micro_summary: "Removed dlclose(pre) after each dlopen in I_InitSound. Crashed at AudioTrack::start()+15 in libmedia.so. Tombstone: SEGV at start()+15 — vtable ABI mismatch between NDK-compiled wrapper and device libmedia."
status: "discarded"
see_also: []
scope: "Removed dlclose(pre) after each dlopen in I_InitSound. Crashed at AudioTrack::start()+15 in libmedia.so. Tombstone: SEGV at start()+15 — vtable ABI mismatch between NDK-compiled wrapper and device libmedia."
discard_reason: "Removing dlclose caused AudioTrack::start()+15 crash — vtable ABI mismatch between NDK-compiled wrapper and device libmedia"
position: 4096
---
