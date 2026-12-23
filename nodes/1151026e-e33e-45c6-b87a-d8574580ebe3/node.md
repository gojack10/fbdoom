---
id: "1151026e-e33e-45c6-b87a-d8574580ebe3"
name: "Playback Path Routing"
micro_summary: "DEFAULT stream routes to RCV (earpiece) not SPK (back speaker). Root cause of quiet DEFAULT volume."
status: "resolved"
see_also: []
scope: "DEFAULT stream routes to RCV (earpiece) not SPK (back speaker). Root cause of quiet DEFAULT volume."
position: 1024
---
The root cause of quiet DEFAULT stream volume.

AudioFlinger's HAL (audio.primary.aries.so) configures the WM8994 codec's Playback Path based on the audio stream type:
- DEFAULT stream → Playback Path = RCV (earpiece) — the tiny speaker at top of phone, designed for holding against ear during calls
- ALARM stream → Playback Path = SPK (back speaker) — the main speaker for audio playback

This explains why ALARM was much louder than DEFAULT: they weren't different volume levels of the same speaker, they were completely different speakers with different physical characteristics.

Fix: In the wrapper's audio_init(), after AudioTrack::start(), wait 200ms for the HAL to finish codec initialization, then forcibly set Playback Path to 2 (SPK) via ALSA ioctl on /dev/snd/controlC0. Combined with max ALSA volumes and Voodoo +30dB gain, the result is full-volume audio through the back speaker on DEFAULT stream.

Warning: The 200ms delay is timing-dependent. If AudioFlinger HAL changes initialization timing, the override may stop working and DEFAULT would silently fall back to earpiece routing.