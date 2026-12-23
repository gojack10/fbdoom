---
id: "3980b92c-9e77-4d3a-a53d-f65bd1190297"
name: "tick_frac spurious +0.5f drift?"
micro_summary: "tick_frac residual had spurious +0.5f causing 0.5 samples/tick tempo drift; removed"
status: "resolved"
see_also: []
scope: "Tick timing in music_render accumulates error due to spurious +0.5f in tick_frac residual. Found via code review of i_android_music.c."
position: 2048
---
## Bug

In `music_render()`, the tick_frac residual calculation had a spurious +0.5f:

```c
// BEFORE (wrong):
tick_frac = tick_samples_f - (float)tick_samples + 0.5f;

// AFTER (correct):
tick_frac = tick_samples_f - (float)tick_samples;
```

After rounding tick_samples_f to nearest integer, the leftover should just be `tick_samples_f - tick_samples`. The extra +0.5f causes tick_frac to drift by 0.5 samples per tick, accelerating music tempo over time.

**Impact**: ~0.05% tempo drift (0.5 samples per ~315 samples/tick). Not audible in short clips but causes measurable tempo shift over a full song.

**Fix**: Removed +0.5f from tick_frac calculation in i_android_music.c.