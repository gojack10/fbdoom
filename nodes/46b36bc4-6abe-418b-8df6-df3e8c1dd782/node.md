---
id: "46b36bc4-6abe-418b-8df6-df3e8c1dd782"
name: "CyanogenMod Settings DB"
micro_summary: "Modify volume_system in CM settings database to boost DEFAULT stream volume"
status: "discarded"
see_also: []
scope: "Modify volume_system in CM settings database to boost DEFAULT stream volume"
discard_reason: "AudioService clamps SYSTEM stream to 5/15 on speaker regardless of database value"
position: 1024
---
Modified volume_system=15 in settings.db via sqlite3 locally then pushed to device. Also set volume_music=15 and volume_alarm=15. After reboot, dumpsys audio showed STREAM_SYSTEM still at 5/15 and STREAM_MUSIC at 11/15. AudioService caches volume at boot and doesn't re-read. Also tried service call media.audio_flinger — transaction numbers differ per ROM, couldn't find working code.

Root issue: AudioService has hardcoded MAX_STREAM_VOLUME per stream type. SYSTEM stream max on speaker is 5/15 on this ROM. Database can say 15 but AudioService clamps.