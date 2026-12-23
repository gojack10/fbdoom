---
id: "b55f992f-1c53-439e-b40a-b031909890bf"
name: "Test Tone"
micro_summary: "Does a raw test tone written on init produce audible sound from doom?"
status: "discarded"
see_also: []
scope: "Does a raw test tone written on init produce audible sound from doom?"
discard_reason: "Wrote 1-second 440Hz square wave (88200 bytes) on audio_init via fn_write. Log confirms write succeeded. User reports no beep. Confirms silence isn't a doom sound-format issue — raw PCM to AudioTrack is also silent from doom process."
position: 2048
---
Added 1-second 440Hz square wave (16384/-16384 amplitude, 44100 samples = 88200 bytes) written via fn_write() on audio_init. Log confirms: "init: test tone written (88200 bytes)". User reports: no beep heard. Confirms the silence isn't a doom sound-format issue — raw PCM written directly to AudioTrack is also silent.