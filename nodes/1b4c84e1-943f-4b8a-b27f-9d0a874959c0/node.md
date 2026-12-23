---
id: "1b4c84e1-943f-4b8a-b27f-9d0a874959c0"
name: "Mixer timing mismatch"
micro_summary: "Mixer slept 12,000µs between writes but produced only 11.61ms of audio per cycle (512 samples @ 44100 Hz). Net drain of 0.41ms/cycle caused AudioTrack buffer to empty over ~21 seconds → AudioFlinger standby timeout (3000ms) → PCM enters standby."
status: "resolved"
see_also: []
scope: "Mixer slept 12,000µs between writes but produced only 11.61ms of audio per cycle (512 samples @ 44100 Hz). Net drain of 0.41ms/cycle caused AudioTrack buffer to empty over ~21 seconds → AudioFlinger standby timeout (3000ms) → PCM enters standby."
position: 4096
---
## 2026-05-17 — Discovery

The mixer slept usleep(12000) between writes but produced only 11.61ms of audio per batch (512 samples @ 44100 Hz). Processing time was negligible (~0.02ms). Net drain of 0.41ms per cycle caused the AudioTrack buffer to empty over ~21 seconds, triggering AudioFlinger's standby timeout (3000ms).

Discovered by: measuring CPU time via /proc/pid/task/tid/stat, correlating with dumpsys mixPeriod (19.95ms), and calculating the exact audio duration per batch.

Fix: changed sleep from hardcoded 12000µs to calculated `(MIXER_BATCH * 1_000_000) / OUT_RATE = 11610µs`. This matches real-time drain rate exactly. See the child node "Buffer drain calculation" for quantified mechanics.