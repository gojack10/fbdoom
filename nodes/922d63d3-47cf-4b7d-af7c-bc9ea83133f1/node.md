---
id: "922d63d3-47cf-4b7d-af7c-bc9ea83133f1"
name: "Mixer ENOBUFS flood"
micro_summary: "Why did doom produce no game sounds despite the AudioTrack init succeeding and the test tone playing?"
status: "resolved"
see_also: []
scope: "Why did doom produce no game sounds despite the AudioTrack init succeeding and the test tone playing?"
position: 2048
---
snd.log showed the mixer thread's first write succeeded (1024 bytes rc=1024), then every subsequent write failed with rc=-19 (ENOBUFS — no buffer space).

Root cause chain:
- AudioTrack buffer was 4096 bytes (set in libaudiowrapper.cpp)
- Mixer thread pushed 512 samples every 2ms = ~255kHz push rate
- audioflinger drains at 44.1kHz (the output sample rate)
- On this single-core device, doom's game loop starves audioflinger of CPU time
- Buffer fills instantly, every write after the first gets ENOBUFS

Three-part fix:
1. Buffer size 4096 → 65536 in libaudiowrapper.cpp (~1.5s drain window)
2. Mixer usleep 2000 → 12000 in i_android_sound.c (push rate ~42.7kHz, slightly below 44.1kHz drain)
3. setpriority(PRIO_PROCESS, 0, 10) in I_InitSound — lowers doom's nice value so audioflinger (mediaserver, nice=10) gets CPU time to drain the buffer

WHY: The mixer pushes faster than audioflinger can drain on a single-core device where doom hogs the CPU. Slower push + bigger buffer + lower doom priority = audioflinger can keep up.

---

### 2026-05-17 01:05 UTC


NOTE 2026-05-16: This fix is not proven. The current blocker is audioflinger standby (standby=1, COLD_IDLE) with PCM handle NULL — not ENOBUFS. The ENOBUFS hypothesis may be a red herring. The open question is tracked at [Why does audio not work?](../9baee93a-85c3-4f4b-aaaa-0c7f1db37fdc/node.md).