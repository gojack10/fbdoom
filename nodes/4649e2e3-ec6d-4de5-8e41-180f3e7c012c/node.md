---
id: "4649e2e3-ec6d-4de5-8e41-180f3e7c012c"
name: "Remove all preloading → RefBase constructor crash"
micro_summary: "Removed all three dlopen preloads (libutils, libstagefright, libmedia). Crashed at RefBase::RefBase()+9 in libutils.so. Root cause: linker didn't run libutils static constructor in dependency order when libaudiowrapper.so loaded via DT_NEEDED."
status: "discarded"
see_also: []
scope: "Removed all three dlopen preloads (libutils, libstagefright, libmedia). Crashed at RefBase::RefBase()+9 in libutils.so. Root cause: linker didn't run libutils static constructor in dependency order when libaudiowrapper.so loaded via DT_NEEDED."
discard_reason: "Removing all preloading caused RefBase constructor crash — linker didn't run libutils static constructor in dependency order"
position: 7168
---
