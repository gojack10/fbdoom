---
id: "af8926a1-a442-4ff9-9dea-73ff4cdeee3e"
name: "Voodoo Sound Module"
micro_summary: "Configure Voodoo Sound kernel module for digital gain and speaker tuning on WM8994 codec"
status: "resolved"
see_also: []
scope: "Configure Voodoo Sound kernel module for digital gain and speaker tuning on WM8994 codec"
position: 5120
---
The Voodoo Sound kernel module (custom kernel mod for Samsung devices) provides hardware-level audio controls via sysfs at /sys/devices/virtual/misc/voodoo_sound/. Key controls:

- digital_gain: range -12000 to +30000 millibels (-12dB to +30dB). Default is -12000 (-12dB attenuation!). Set to +30dB max.
- speaker_tuning: 0/1. Enables speaker-specific tuning/amp configuration. Set to 1.
- Additional controls available: headphone_eq (5-band), headphone_amplifier_level, mono_downmix, stereo_expansion, dac_direct, dac_osr128, fll_tuning, recording_preset

Voodoo Sound gain is applied in the codec DSP — it's hardware-level amplification after the PCM stream, before the speaker amplifier. This is why it doesn't clip or distort like software amplification.