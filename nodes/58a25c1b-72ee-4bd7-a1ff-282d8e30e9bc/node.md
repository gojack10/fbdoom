---
id: "58a25c1b-72ee-4bd7-a1ff-282d8e30e9bc"
name: "RefBase init order crash"
micro_summary: "Original crash: RefBase::RefBase() SEGV_ACCERR because libutils.so static init hadn't run. Initial preloading fix was incomplete — see RefBase crash regression for current working fix."
status: "resolved"
see_also: []
scope: "Why did doom crash at I_InitSound when creating AudioTrack?"
position: 1024
---
Doom crashed at I_InitSound → audio_init → AudioTrack constructor → RefBase::RefBase() with SEGV_ACCERR (fault addr 0x40ae9060).

Root cause: libutils.so's static constructor (which initializes RefBase::gRefBaseStatics) hadn't run when doom dlopen'd libaudiowrapper.so. The dynamic linker loaded libutils.so as a transitive dependency but didn't run its constructor in the right order.

Initial fix in i_android_sound.c — preload framework libs before loading the wrapper. However, this original fix was incomplete:
- dlclose after preloading resets RefBase statics (see [RefBase crash regression](../f70a85f9-c66d-4eb1-861c-84bfcd3f6b1f/node.md))
- Preloading libstagefright_foundation.so causes SIGFPE in AudioTrack constructor
- Preloading libmedia.so with RTLD_GLOBAL causes AudioTrack::start()+15 vtable crash

Current working fix (see [RefBase crash regression](../f70a85f9-c66d-4eb1-861c-84bfcd3f6b1f/node.md) for full details):
```
dlopen("libutils.so", RTLD_NOW | RTLD_GLOBAL);  // keep handle, never dlclose
dlopen("/data/local/bin/libaudiowrapper.so", RTLD_NOW);
```
Do NOT preload libstagefright_foundation.so or libmedia.so.

ndk-stack trace: RefBase::RefBase()+9 → AudioTrack::AudioTrack()+18 → audio_init+140