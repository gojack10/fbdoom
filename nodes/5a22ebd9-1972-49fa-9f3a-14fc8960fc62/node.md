---
id: "5a22ebd9-1972-49fa-9f3a-14fc8960fc62"
name: "Bionic malloc corruption"
micro_summary: "Root cause of RefBase crash: Gingerbread bionic malloc returns corrupted addresses after doom's ~28MB of WAD/zone/texture pre-allocations. operator new calls malloc, gets a pointer near the end of an mmap region, AudioTrack constructor writes beyond the mapping → SEGV_MAPERR."
status: "resolved"
see_also: []
scope: "Root cause of RefBase crash: Gingerbread bionic malloc returns corrupted addresses after doom's ~28MB of WAD/zone/texture pre-allocations. operator new calls malloc, gets a pointer near the end of an mmap region, AudioTrack constructor writes beyond the mapping → SEGV_MAPERR."
position: 1024
---
Proved with probe_heap_minimal: pre-allocating >=20MB before audio_init causes the same crash (SEGV_MAPERR at RefBase::RefBase+9). Pre-allocating <=16MB works (ASLR-dependent). Fault address is always 0x60 bytes beyond the end of an anonymous mmap mapping — the malloc return value is at the last few bytes of a mapped region, and the AudioTrack constructor writes past it.

Fix: placement new with static buffer (char g_track_mem[512]) in libaudiowrapper.so's BSS. This bypasses operator new entirely, avoiding the corrupted malloc. Build requires -I$NDK_STLPORT/include for the <new> header.