---
id: "335c1a3a-8b92-4630-803a-7a7528d8b7d1"
name: "Menu 0-15 → *8 scaling"
micro_summary: "Menu stores 0-15, backend expects 0-127 — the /* *8 */ comments were the fix that was never applied"
status: "resolved"
see_also: []
scope: "Volume values were always capped at 15/127 ≈ 12%. The /* *8 */ comments were the fix that was never applied. Menu stores 0-15, backend expects 0-127."
position: 3072
---
## Root Cause

`snd_SfxVolume` and `snd_MusicVolume` range 0-15 in the menu but S_Set*Volume expects 0-127. The `/* *8 */` comments in m_menu.c and d_main.c were reminders that the multiplication was never implemented. Volume was always capped at 15/127 ≈ 12% (-18dB).

## Fix

Menu 0-15 → multiply by 8 → backend 0-127. S_Set*Volume stores `volume / 8` back into snd_*Volume so S_GetSoundVolumes (which expects 0-15 for distance calculations) still works correctly.

Chain: menu 0-15 → *8 → backend 0-127 → /8 → store back 0-15.