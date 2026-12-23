---
id: "1a8f5dde-7f9d-4f4f-ac43-2d61dda96d3e"
name: "Preload libutils RTLD_NOW only → RefBase crash (symbols not visible)"
micro_summary: "dlopen libutils with RTLD_NOW (local visibility). libaudiowrapper's DT_NEEDED loaded a second libutils instance without running its constructor. RefBase::gRefBaseStatics uninitialized. Same RefBase crash."
status: "discarded"
see_also: []
scope: "dlopen libutils with RTLD_NOW (local visibility). libaudiowrapper's DT_NEEDED loaded a second libutils instance without running its constructor. RefBase::gRefBaseStatics uninitialized. Same RefBase crash."
discard_reason: "Preloading libutils with RTLD_NOW (local visibility) caused RefBase crash — symbols not visible to libaudiowrapper.so's DT_NEEDED, linker loaded second libutils instance without constructor"
position: 6144
---
