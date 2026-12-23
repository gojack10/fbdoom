---
id: "d8fbd60d-ce8b-4a69-88ca-1f0ed2984d90"
name: "Volume Ceiling"
micro_summary: "SOLVED. Root cause: DEFAULT→earpiece, not back speaker. Fix: ALSA SPK override + Voodoo +30dB + soft clipper. Individual probe results in children."
status: "in_progress"
see_also: []
scope: "SOLVED. Volume too low because AudioFlinger HAL routes DEFAULT stream to earpiece (RCV), not back speaker (SPK). Fix: wrapper forces Playback Path=SPK via ALSA ioctl after 200ms delay, combined with Voodoo Sound digital_gain=+30dB, ALSA volumes=max, and soft clipper. See children for individual probe results."
warnings: "The 200ms delay in wrapper audio_init is timing-dependent. If AudioFlinger HAL changes codec init timing, the SPK path override may stop working and DEFAULT stream would silently fall back to earpiece routing."
position: 8192
---
SOLVED via ALSA mixer + Voodoo Sound.

Root cause: AudioFlinger HAL routes DEFAULT stream to the earpiece (RCV), not the back speaker (SPK). The earpiece is a tiny phone-call speaker — inherently quiet. ALARM stream naturally routes to SPK (back speaker).

Fix: wrapper audio_init adds 200ms delay after AudioTrack::start(), then forces Playback Path=2 (SPK) via ALSA ioctl on /dev/snd/controlC0. Combined with Voodoo Sound digital_gain=+30dB (via sysfs), ALSA Playback Volume=63, Playback Spkr Volume=63, and soft clipper in mixer. Master gain bumped from 0.22 to 0.25.

The 200ms delay is needed because AudioFlinger HAL resets the codec registers during output stream initialization — our ALSA init must wait for the HAL to finish before overriding.

Individual probe results in children.