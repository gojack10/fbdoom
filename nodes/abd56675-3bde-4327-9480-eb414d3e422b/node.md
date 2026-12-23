---
id: "abd56675-3bde-4327-9480-eb414d3e422b"
name: "Dalvik VM init crash"
micro_summary: "Why does dalvikvm/app_process crash when starting a new Dalvik VM on this CM 4.2.2 ROM? Tombstone shows SIGSEGV at dvmAbort during dvmGcStartupClasses — can't find system classes in bootclasspath."
status: "discarded"
see_also: []
scope: "Why does dalvikvm/app_process crash when starting a new Dalvik VM on this CM 4.2.2 ROM? Tombstone shows SIGSEGV at dvmAbort during dvmGcStartupClasses — can't find system classes in bootclasspath."
discard_reason: "Dalvik VM crashes during init on this CM 4.2.2 ROM — dvmAbort at dvmFindSystemClass during dvmGcStartupClasses. New VM instances can't start separately from Zygote."
position: 4096
---
Dalvik VM crashes at startup on this CM 4.2.2 ROM when invoked via standalone dalvikvm or app_process. Tombstone analysis:

signal 11 (SIGSEGV), fault addr deadd00d (Dalvik abort marker)
#00 dvmAbort+75 (libdvm.so)
#01 dvmFindSystemClass+2 (libdvm.so) — called from dvmGcStartupClasses
#02 dvmGcStartupClasses+6 (libdvm.so)
#03 dvmStartup+1208 (libdvm.so)
#04 JNI_CreateJavaVM+544 (libdvm.so)
#05 android::AndroidRuntime::startVm+1604 (libandroid_runtime.so)
#06 android::AndroidRuntime::start+176 (libandroid_runtime.so)

Both dalvikvm and app_process crash identically. The VM tries to find a GC-related system class (likely java.lang.ref.Reference or similar) during startup and aborts because it can't resolve it from the bootclasspath.

Only the Zygote process (pid 2200, forked by init) can successfully run Java on this ROM. New VM instances can't initialize.