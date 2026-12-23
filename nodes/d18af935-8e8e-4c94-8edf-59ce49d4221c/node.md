---
id: "d18af935-8e8e-4c94-8edf-59ce49d4221c"
name: "Mixer thread liveness"
micro_summary: "Does doom's mixer thread survive after touch input? Check /proc/pid/task for thread count, check snd.log for mixer write timestamps. Run doom, capture state before and after touchscreen interaction."
status: "resolved"
see_also: []
scope: "Does doom's mixer thread survive after touch input? Check /proc/pid/task for thread count, check snd.log for mixer write timestamps. Run doom, capture state before and after touchscreen interaction."
position: 3072
---
## 2026-05-17 — Probe complete: mixer thread is alive and using negligible CPU (~0.16%). Audio drop was NOT caused by CPU starvation. Root cause was mixer timing (12ms sleep vs 11.6ms audio per cycle) causing AudioTrack buffer to drain → AudioFlinger standby. Fixed by calculating sleep from sample rate: SLEEP_US = (MIXER_BATCH * 1000000) / OUT_RATE = 11610 µs.

## Key measurements
- Main thread CPU: ~37% (not pegged — earlier 107% reading was wrong field mapping)
- Mixer thread CPU: ~0.16% (negligible)
- PCM opens naturally when data flows (mediaserver GID=1005=audio, can access /dev/snd/pcmC0D0p)
- ALARM stream (type 4) routes to earpiece (device 2) — inaudible unless held to ear
- DEFAULT stream (type 6) routes to speaker (device 1) — audible
- Mixer had bug: `wrote` counter prevented multi-channel accumulation; only first active channel produced output. Fixed by using int32 accumulator + per-channel wrote tracking.