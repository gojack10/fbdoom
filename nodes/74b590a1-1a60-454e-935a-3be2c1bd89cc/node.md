---
id: "74b590a1-1a60-454e-935a-3be2c1bd89cc"
name: "Preload libutils RTLD_GLOBAL only → doom starts, PCM closed, no audio"
micro_summary: "The working init sequence — dlopen libutils RTLD_GLOBAL, no dlclose, no stagefright, no media preload. Doom starts without crashing. But audioflinger PCM handle is NULL (mPcm=0x0). AudioTrack writes succeed but hardware stays in standby."
status: "discarded"
see_also: []
scope: "The working init sequence — dlopen libutils RTLD_GLOBAL, no dlclose, no stagefright, no media preload. Doom starts without crashing. But audioflinger PCM handle is NULL (mPcm=0x0). AudioTrack writes succeed but hardware stays in standby."
discard_reason: "Working init sequence (libutils RTLD_GLOBAL only) — doom starts without crashing but audioflinger PCM handle is NULL. AudioTrack writes succeed but hardware stays in standby."
position: 8192
---
