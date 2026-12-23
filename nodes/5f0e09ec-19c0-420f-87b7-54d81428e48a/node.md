---
id: "5f0e09ec-19c0-420f-87b7-54d81428e48a"
name: "Default volume too low"
micro_summary: "Default SFX volume was 8/127 — barely audible through speaker at game's default settings. Bumped to 75. Music volume also bumped to 75 for consistency."
status: "resolved"
see_also: []
scope: "Default SFX volume was 8/127 — barely audible through speaker at game's default settings. Bumped to 75. Music volume also bumped to 75 for consistency."
position: 4096
---
## 2026-05-17 — Fix

Default SFX volume was 8/127 — barely audible through the speaker at game's default settings, especially with DOOM's low-resolution 8-bit PCM sounds. Bumped to 75/127 (~60% volume). Music volume also bumped to 75 for consistency.

Changed in m_misc.c:
```
{"sfx_volume",&snd_SfxVolume, 75},
{"music_volume",&snd_MusicVolume, 75},
```

Rationale: the mixer converts 8-bit unsigned PCM to 16-bit signed and applies channel volume. With vol=8, max output was ~2048 (16-bit range ±32767). With vol=75, max output is ~15360 — audible without distortion.