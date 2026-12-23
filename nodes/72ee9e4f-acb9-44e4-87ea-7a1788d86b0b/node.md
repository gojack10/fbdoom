---
id: "72ee9e4f-acb9-44e4-87ea-7a1788d86b0b"
name: "Doom Playback"
micro_summary: "Does doom produce audible sound through the Android audio backend (i_android_sound.c → libaudiowrapper.so → AudioTrack)?"
status: "in_progress"
see_also: []
scope: "Does doom produce audible sound through the Android audio backend (i_android_sound.c → libaudiowrapper.so → AudioTrack)?"
warnings: "Audioflinger state may be corrupted after repeated crashes — reboot before trusting silence results. For dlopen/preload crash modes, see [[Crash Probe Map|8c399c6d-533e-4411-b174-893a1d92df1e]] warnings."
position: 1024
---
Doom's audio backend now produces audible output. Two root causes fixed: bionic malloc corruption (RefBase crash — placement new fix) and MUSIC stream -Inf dB (ALARM stream fix). See [Why does audio not work?](../9baee93a-85c3-4f4b-aaaa-0c7f1db37fdc/node.md) for resolved findings.

Remaining issue: audio drops after touch input. PCM enters standby (mPcm=0x0, standby=1) while doom still runs. See [Audio drops after touch input](../b3ab9a6b-4f47-414f-a793-17a164b5b82a/node.md).

---

### 2026-05-17 22:15 UTC

All audio issues resolved. Doom produces audible sound through the speaker at full volume (75/127) with low latency (~46ms). Multiple sound effects mix simultaneously. See [Why does audio not work?](../9baee93a-85c3-4f4b-aaaa-0c7f1db37fdc/node.md) for complete root-cause analysis.

---

### 2026-05-18 — Music playback working

Music now plays through the same AudioTrack as SFX. Software MIDI synth converts MUS→MIDI via mus2midi.cpp, renders sine-wave wavetable PCM, mixed into the SFX accumulator in the mixer thread. See [Music Backend](../815cc6c0-ac51-436a-bc5d-f88bd0da00da/node.md) for architecture and the complete list of fixes that eliminated distortion.