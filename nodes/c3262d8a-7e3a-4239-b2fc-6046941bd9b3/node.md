---
id: "c3262d8a-7e3a-4239-b2fc-6046941bd9b3"
name: "setVolume Amplification"
micro_summary: "Tried AudioTrack::setVolume() with values > 1.0 to amplify signal — ROM clamped at 1.0"
status: "discarded"
see_also: []
scope: "Tried AudioTrack::setVolume() with values > 1.0 to amplify signal — ROM clamped at 1.0"
discard_reason: "setVolume(>1.0) clamped to 1.0 by ROM — no effect on output volume"
position: 2048
---
AudioTrack::setVolume(2.0f, 2.0f) → no audible difference. Tried 8.0f, then 20.0f. All produce same volume as 1.0f. ROM clamps setVolume to 1.0 — amplification beyond that is silently ignored by AudioFlinger.