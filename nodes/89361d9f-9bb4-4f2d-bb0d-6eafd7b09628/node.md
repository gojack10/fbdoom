---
id: "89361d9f-9bb4-4f2d-bb0d-6eafd7b09628"
name: "Preload libutils + libstagefright RTLD_NOW → SIGFPE"
micro_summary: "Added libstagefright_foundation preload alongside libutils. Crashed with SIGFPE (floating-point exception) in AudioTrack constructor. Not RefBase — different crash signal."
status: "discarded"
see_also: []
scope: "Added libstagefright_foundation preload alongside libutils. Crashed with SIGFPE (floating-point exception) in AudioTrack constructor. Not RefBase — different crash signal."
discard_reason: "Preloading libstagefright_foundation.so caused SIGFPE (floating-point exception) in AudioTrack constructor. Isolated via probe_audio_init."
position: 10240
---
