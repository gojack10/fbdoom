---
id: "8c399c6d-533e-4411-b174-893a1d92df1e"
name: "Crash Probe Map"
micro_summary: "All preloading-sequence configurations tested during 2026-05-16 session. Every approach crashed or failed. This maps the boundary of viable dlopen configurations for libaudiowrapper.so loading."
status: "discarded"
see_also: []
scope: "All preloading-sequence configurations tested during 2026-05-16 session. Every approach crashed or failed. This maps the boundary of viable dlopen configurations for libaudiowrapper.so loading."
warnings: "Never dlclose libutils handle after dlopen — resets RefBase::gRefBaseStatics → SEGV_ACCERR on AudioTrack constructor\nNever preload libstagefright_foundation.so — causes SIGFPE (floating-point exception) in AudioTrack constructor\nNever preload libmedia.so with RTLD_GLOBAL — vtable ABI mismatch between NDK-compiled wrapper and device libmedia crashes AudioTrack::start()\nNever kill/restart mediaserver during audio testing — PCM device becomes permanently inaccessible (mPcm=0x0) until full reboot"
discard_reason: "Hub for all preloading-sequence crash probes from 2026-05-16 session. Every configuration tested crashed or failed — this maps the boundary of viable dlopen approaches."
position: 4096
---
