---
id: "1dbb4f5b-e47a-49b4-ba42-ab89de420c09"
name: "master_gain 1.0"
micro_summary: "master_gain 0.5→1.0 — old gain staging cut everything -6dB. Soft-clipper handles peaks."
status: "resolved"
see_also: []
scope: "With volume sliders fixed and double-attenuation removed, master_gain 0.5 was still cutting everything -6dB. Bumped to 1.0 with soft-clipper for peak handling."
position: 1024
---
## Root Cause

With double-attenuation removed and volume sliders fixed, master_gain 0.5 was still cutting all output to half amplitude (-6dB). The old 0.5 value was a conservative gain staging fix from when music was first added, but with proper volume control it unnecessarily limits loudness.

## Fix

master_gain 0.5 → 1.0 in i_android_sound.c mixer thread. The soft-clipper handles any peaks from SFX+music summing at full gain. Max volume is now 0dB (full int16 range) instead of -6dB.