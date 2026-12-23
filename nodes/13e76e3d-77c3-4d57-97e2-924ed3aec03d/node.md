---
id: "13e76e3d-77c3-4d57-97e2-924ed3aec03d"
name: "Stream type routing"
micro_summary: "ALARM stream type (4) routes audio to earpiece (device 2) — inaudible unless held to ear. DEFAULT stream (6) routes to loudspeaker (device 1) at 0 dB volume. Discovery came from comparing dumpsys mDevices across stream types on the aries board (WM8994 codec)."
status: "resolved"
see_also: []
scope: "ALARM stream type (4) routes audio to earpiece (device 2) — inaudible unless held to ear. DEFAULT stream (6) routes to loudspeaker (device 1) at 0 dB volume. Discovery came from comparing dumpsys mDevices across stream types on the aries board (WM8994 codec)."
position: 5120
---
## 2026-05-17 — Discovery

ALARM stream type (4) routes audio to device 2 (earpiece) on this aries board with WM8994 codec. DEFAULT stream type (6) routes to device 1 (loudspeaker). Discovery came from comparing dumpsys mDevices across stream types during testing.

The earpiece is the tiny phone-call speaker at the top of the phone — inaudible at arm's length unless held to the ear. The loudspeaker is the main speaker at the bottom.

Stream volumes from dumpsys: DEFAULT (6) = 0 dB, ALARM (4) = -Inf dB. But ALARM's -Inf dB didn't actually mute output — AudioTrack::setVolume(1.0f, 1.0f) overrode it at the track level. The real issue was routing, not volume.

Fix: changed stream type from AUDIO_STREAM_ALARM to AUDIO_STREAM_DEFAULT in audioflinger_wrapper.cpp.