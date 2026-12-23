---
id: "ab154048-3446-4ade-bf7d-e638849f4b88"
name: "Dual-Speaker Separation"
micro_summary: "Route SFX to back speaker (ALARM) and music to earpiece (DEFAULT) for stereo effect. Physically possible — earpiece (RCV) and back speaker (SPK) are separate hardware. AudioFlinger mixes to one PCM but WM8994 codec can route L/R independently."
status: "deferred"
see_also: []
scope: "Route SFX to back speaker (ALARM) and music to earpiece (DEFAULT) for stereo effect. Physically possible — earpiece (RCV) and back speaker (SPK) are separate hardware. AudioFlinger mixes to one PCM but WM8994 codec can route L/R independently."
deferred_reason: "Physically possible (separate earpiece and back speaker) but not priority. Next focus is music instrument synthesis."
position: 5120
---
Confirmed AudioFlinger has one mixer thread per output device. Both ALARM and DEFAULT AudioTracks feed the same mixer → same PCM device (pcmC0D0p) → physically the same speaker. Cannot separate at AudioFlinger level.

BUT: The WM8994 codec has two output paths — SPK (back speaker) and RCV (earpiece). These are physically separate speakers. The codec can route left channel to one and right channel to the other. Dual AudioTrack (ALARM→SPK, DEFAULT→RCV) with channel mapping could achieve separate-speaker output.

Deferred: Nice-to-have. Next priority is music instrument synthesis.