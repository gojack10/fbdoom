---
id: "a3cd8827-4083-4b74-b068-ac34aad74fed"
name: "MUSIC stream -Inf dB"
micro_summary: "Root cause of silent audio: audioflinger's MUSIC stream (type 3) has -Inf dB volume on this CM 4.2.2 ROM, silently dropping all AudioTrack output. ALARM stream (type 4) at -4.5 dB works."
status: "resolved"
see_also: []
scope: "Root cause of silent audio: audioflinger's MUSIC stream (type 3) has -Inf dB volume on this CM 4.2.2 ROM, silently dropping all AudioTrack output. ALARM stream (type 4) at -4.5 dB works."
position: 3072
---
Confirmed via dumpsys media.audio_flinger: stream 3 volume is -Inf dB while streams 4 (ALARM, -4.5 dB) and 6 (0 dB) are audible. User heard system sounds but not our tones — system sounds use non-MUSIC streams. Fix: change AUDIO_STREAM_MUSIC to AUDIO_STREAM_ALARM in audioflinger_wrapper.cpp. User confirmed ALARM tone was loud.