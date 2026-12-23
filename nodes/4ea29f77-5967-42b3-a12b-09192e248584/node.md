---
id: "4ea29f77-5967-42b3-a12b-09192e248584"
name: "Config normalization on M_LoadDefaults"
micro_summary: "M_LoadDefaults sets volumes to 75 (0-127 range), normalize to 0-15 via (75+4)/8"
status: "resolved"
see_also: []
scope: "Config file stores volumes in 0-127 range (default 75) but menu slider uses 0-15. Normalize on load: (75+4)/8 = 9."
position: 1024
---
## Root Cause

M_LoadDefaults sets volumes from the defaults table, which stores 0-127 values (sfx_volume=75, music_volume=75). But the menu slider operates in 0-15 range. Passing 75 directly breaks the slider display and causes incorrect volume calculation in S_GetSoundVolumes.

## Fix

Added normalization in M_LoadDefaults: if snd_SfxVolume/MusicVolume > 15, divide by 8 with rounding: (value + 4) / 8. This converts config values from 0-127 range to 0-15 range for the menu slider.