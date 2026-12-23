---
id: "5beb1e23-2fca-4a23-97a8-9043fd7a1965"
name: "Remove SFX double-attenuation"
micro_summary: "Per-channel volume capped at snd_SfxVolume AND mixer gain → ~5.5% amplitude at max slider. Removed per-channel cap."
status: "resolved"
see_also: []
scope: "SFX were attenuated twice: per-channel capped at snd_SfxVolume AND global mixer gain. Removed per-channel cap, let global mixer handle all volume control."
position: 4096
---
## Root Cause

SFX volume was applied twice:
1. Per-channel cap: `S_GetSoundVolumes()` caps `*vol` at `snd_SfxVolume` (0-15) before passing to `I_StartSound()`.
2. Global mixer gain: `sfx_volume / 127` applied in mixer thread.

At max slider: 15/127 × 120/127 × master_gain(0.5) ≈ 5.5% amplitude (-25dB).

## Fix

Changed S_GetSoundVolumes to use 127 as the base volume (full) for all three distance calculation paths. Per-channel volume is no longer capped by snd_SfxVolume — the global mixer sfx_volume handles all volume control. Distance attenuation still works normally.