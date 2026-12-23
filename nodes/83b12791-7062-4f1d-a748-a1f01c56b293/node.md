---
id: "83b12791-7062-4f1d-a748-a1f01c56b293"
name: "I_SetSfxVolume + global sfx_volume"
micro_summary: "Added I_SetSfxVolume() with global sfx_volume variable applied in mixer thread for real-time slider response"
status: "resolved"
see_also: []
scope: "No I_SetSfxVolume existed — slider values went nowhere. Added global sfx_volume variable applied in mixer thread for real-time slider response."
position: 2048
---
## Root Cause

S_SetSfxVolume() in s_sound.c only stored snd_SfxVolume (affecting new sounds at start-time) but had no per-frame gain in the mixer thread. Currently playing sounds never changed volume when the slider moved.

## Fix

Added global `sfx_volume` (0-127) in i_android_sound.c, applied as a float multiplier on the SFX accumulation buffer before music mixing. Added `I_SetSfxVolume()` declaration in i_sound.h and implementation in i_android_sound.c. Wired S_SetSfxVolume() to call I_SetSfxVolume().

No peaking risk: SFX gain is applied BEFORE the existing master_gain + soft-clipper chain, so reducing volume only reduces signal.