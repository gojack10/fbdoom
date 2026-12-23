---
id: "5f21d656-9773-45f0-a7e3-f18af06b152b"
name: "Process context kills audio"
micro_summary: "Mixer writes succeed but audioflinger stays in standby with PCM handle NULL. ENOBUFS is an unproven hypothesis — the open question is tracked in Why does audio not work?."
status: "discarded"
see_also: []
scope: "Is doom's process context itself the blocker for AudioTrack output? Test by forking a child that plays audio via test_audiowrapper."
warnings: "Read the Crash Probe Map child node warnings before any dlopen/preload changes — covers all known crash modes (dlclose resets RefBase, libstagefright SIGFPE, libmedia vtable mismatch, mediaserver kill bricks PCM)."
discard_reason: "Superseded. The \"process context kills audio\" theory was wrong — audio silence was caused by two resolved issues: bionic malloc corruption (RefBase crash) and MUSIC stream -Inf dB (silent AudioTrack). Both are fixed. The remaining open question (audio drops after touch input) is tracked as a child of [[Why does audio not work?|9baee93a-85c3-4f4b-aaaa-0c7f1db37fdc]] — \"Audio drops after touch input\"."
position: 3072
---
Modified doom's I_InitSound to fork() a child that execl()s test_audiowrapper.

Result: child is also silent. Even after close(3..128) + setsid() before exec.

This means something doom does at process startup affects ALL descendants' audio, even after fork+exec replaces the address space and closes all fds. Not an fd issue, not a memory mapping issue, not a thread issue.

Inherited process attributes that could affect audio:
- cgroup membership (CPU/io scheduling)
- Scheduling policy/priority (SCHED_OTHER vs SCHED_FIFO)
- Session/process group
- RLIMIT settings
- Some kernel-level state tied to the process

Narrowed search space: the blocker is a process-level attribute set by doom's startup that persists through fork+exec.

---

### 2026-05-16 21:32 UTC

## 2026-05-16 session end — partial resolution

Previously surviving hypothesis: the Mixer ENOBUFS flood child. Process attributes ruled out (see the Process attribute comparison child). Fork+exec child silence remains open (Fork+exec child re-examined). Regression during fix: see the RefBase crash regression child.

**Updated 2026-05-17:** ENOBUFS hypothesis is not proven — the current blocker is audioflinger standby with PCM handle NULL. See the children nodes Why does audio not work? and Crash Probe Map for the full terrain map.

---

### 2026-05-17 03:34 UTC

### 2026-05-16 Java AudioTrack probe

Java AudioTrack via dalvikvm is also blocked — Dalvik VM can't start a new instance on this CM 4.2.2 ROM. Crashes at dvmAbort (dvmFindSystemClass during dvmGcStartupClasses). See [Java AudioTrack via dalvikvm](../0eabae57-f94a-4970-abb7-0a364f51487c/node.md) for the full probe decomposition.

Both C++ and Java AudioTrack paths converge on the same dead end: doom's process context blocks audio output.