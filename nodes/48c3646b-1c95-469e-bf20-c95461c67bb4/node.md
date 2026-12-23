---
id: "48c3646b-1c95-469e-bf20-c95461c67bb4"
name: "Preload libutils only, exclude stagefright → probe works, doom RefBase crash"
micro_summary: "Isolated libstagefright as SIGFPE cause via probe_audio_init. Probe succeeded with libutils-only preload. But doom with same code crashed RefBase — dlopen without RTLD_GLOBAL doesn't share symbols across dlopen calls in doom's process context."
status: "discarded"
see_also: []
scope: "Isolated libstagefright as SIGFPE cause via probe_audio_init. Probe succeeded with libutils-only preload. But doom with same code crashed RefBase — dlopen without RTLD_GLOBAL doesn't share symbols across dlopen calls in doom's process context."
discard_reason: "Preloading libutils only (no stagefright) worked in probe but doom still crashed RefBase — dlopen without RTLD_GLOBAL doesn't share symbols across dlopen calls in doom's process context"
position: 5120
---
