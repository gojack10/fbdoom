---
id: "6a04b516-0d15-4344-9199-52c6350c2b84"
name: "Mixer accumulation bug"
micro_summary: "Mixer only played one sound at a time. The wrote counter was shared across all channels — after the first active channel produced 512 samples, wrote == MIXER_BATCH and all subsequent channels were skipped. Fix: int32 accumulation buffer + per-channel ch_wrote tracking + clamp to int16."
status: "resolved"
see_also: []
scope: "Mixer only played one sound at a time. The wrote counter was shared across all channels — after the first active channel produced 512 samples, wrote == MIXER_BATCH and all subsequent channels were skipped. Fix: int32 accumulation buffer + per-channel ch_wrote tracking + clamp to int16."
position: 7168
---
## 2026-05-17 — Discovery

The mixer's inner loop used a shared `wrote` counter incremented per-sample per-channel:
```
for (i = 0; i < MIXER_BATCH && wrote < MIXER_BATCH; i++) {
    buf[i] = (int16_t)sample;
    wrote++;
}
```
After the first active channel produced 512 samples, `wrote == MIXER_BATCH` and all subsequent channels were skipped by the `wrote < MIXER_BATCH` condition. Only one sound played at a time.

Fix: accumulate into int32 buffer (allows summing multiple channels without clipping), track per-channel `ch_wrote` independently, clamp final sum to int16 range before writing to AudioTrack.

Also increased output rate from 22050 Hz (original comment) to 44100 Hz (actual rate used in test_audiowrapper). The resampling ratio `11025.0f / OUT_RATE` was correct for 44100 all along — the comment was stale.