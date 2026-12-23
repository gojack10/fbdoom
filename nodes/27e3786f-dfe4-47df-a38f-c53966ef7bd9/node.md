---
id: "27e3786f-dfe4-47df-a38f-c53966ef7bd9"
name: "ALSA WM8994 Codec Controls"
micro_summary: "Probe and configure ALSA mixer controls on WM8994 Wolfson codec via /dev/snd/controlC0. alsa_ctl.c tool created to list/set controls."
status: "resolved"
see_also: []
scope: "Probe and configure ALSA mixer controls on WM8994 Wolfson codec via /dev/snd/controlC0. alsa_ctl.c tool created to list/set controls."
position: 4096
---
alsa_ctl.c tool created to probe and set ALSA controls via /dev/snd/controlC0 ioctl. The Samsung Fascinate uses a WM8994 Wolfson audio codec with Samsung-customized registers.

10 controls found on WM8994:
- Playback Volume (numid=1): 0-63, stereo — master digital volume
- Playback Spkr Volume (numid=2): 0-63, stereo — speaker path volume
- Playback Headset Volume (numid=3): 0-63, stereo — headphone volume
- Playback Path (numid=5): ENUM with values OFF, RCV (earpiece), SPK (back speaker), HP (headphones), BT, SPK_HP, RING_SPK
- Voice Call Path (numid=6): similar routing for voice calls
- Capture Volume, Capture MIC Path, Input Source, FM Radio Path, Codec Status

AudioFlinger HAL resets some controls on stream start: Playback Volume goes to 57, Playback Spkr Volume right channel sometimes set to 0. The wrapper's ALSA init overrides these back to max after 200ms delay.

Audio HAL module: audio.primary.aries.so
PCM format: S16_LE, 2 channels, 44100 Hz, period_size=880, buffer_size=1760