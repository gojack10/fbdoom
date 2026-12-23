---
id: "7d6cf866-bd03-428c-9db1-832dc1e08182"
name: "CC7 volume handling"
micro_summary: "CC7 channel volume added. MUS needs it for dynamics. Fix correct, still corrupted."
status: "discarded"
see_also: []
scope: "MUS format uses CC7 for note shaping/dynamics. Parser ignored CC7 events entirely. Fix: parse CC7 events, apply as per-channel volume multiplier. Correct fix but did not resolve E1M2 corruption."
discard_reason: "CC7 handling is correct (parse MIDI_EVENT_CTRL_CHANGE, apply as per-channel volume multiplier) but did not resolve the corruption. Even with CC7 disabled, raw playback still sounds wrong."
position: 11264
---
