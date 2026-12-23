---
id: "58173fe5-2119-4f60-834d-5f2f840e78f8"
name: "master_gain too low after music?"
micro_summary: "SFX gain dropped 19dB when music support added (256→128 + master_gain 0.25); fix: master_gain 0.25→0.5"
status: "resolved"
see_also: []
scope: "Why SFX became crackly/quiet after FluidSynth integration. Traced via git diff to music support commit, not FluidSynth itself."
position: 1024
---
## Root Cause

git diff b40d45e..2f17595 shows the music support commit made two changes that combined to reduce SFX by ~19dB:

1. **SFX gain halved**: `vol * 256 / 127` → `vol * 128 / 127` (-6dB)
2. **master_gain added**: direct int16 clamp → `acc * 0.25f` before soft-clip (-12dB)

Before music: each SFX channel contributed ±16384 to accumulator, simple clamp at ±32768.
After music: each SFX channel contributes ±8192, then multiplied by 0.25 → ±2048 output.

**Fix**: master_gain 0.25→0.5 in i_android_sound.c. SFX now audible on device (confirmed via snd.log max_abs values).

**WHY it works**: The gain reduction was intentional (make headroom for music) but overcorrected. Doubling master_gain restores SFX to reasonable level while still leaving headroom for music mixing.