---
id: "da640b2d-b644-4bde-b8fb-b5f05e44b38e"
name: "Process attribute comparison"
micro_summary: "Do doom and test_audiowrapper differ in inherited process attributes (scheduler, priority, cgroup, capabilities)?"
status: "discarded"
see_also: []
scope: "Do doom and test_audiowrapper differ in inherited process attributes (scheduler, priority, cgroup, capabilities)?"
discard_reason: "Process attributes (scheduler, priority, cgroup, capabilities) are identical between doom and test_audiowrapper — ruled out as root cause of audio silence"
position: 1024
---
Compared doom vs test_audiowrapper process context from /proc/PID/status, /proc/PID/sched, /proc/PID/cgroup:

test_audiowrapper (standalone, audio works):
- policy: 0 (SCHED_OTHER), prio: 120
- cgroup: 2:cpu:/ and 1:cpuacct:/uid/0
- CapEff: ffffffffffffffff (full capabilities)
- nice: 0

doom (game sounds silent):
- policy: 0 (SCHED_OTHER), prio: 104
- cgroup: 2:cpu:/ and 1:cpuacct:/uid/0
- CapEff: ffffffffffffffff (full capabilities)
- nice: 0 (before setpriority fix)

Verdict: identical cgroup, scheduler policy, capabilities. Priority differs slightly (120 vs 104) but both are SCHED_OTHER so not a blocker. Ruled out cgroup/scheduler/capabilities as root cause of audio silence.