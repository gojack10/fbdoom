---
id: "bd536cdb-09e3-484b-9f00-105a36b07e10"
name: "No per-channel replacement (polyphonic stacking)"
micro_summary: "Remove per-channel note replacement — allow notes to stack polyphonically. DOOM might be polyphonic per channel, not monophonic."
status: "discarded"
see_also: []
scope: "Remove per-channel note replacement — allow notes to stack polyphonically. DOOM might be polyphonic per channel, not monophonic."
discard_reason: "Hit MAX_N=128 immediately — 4072 notes with no replacement exceeded voice pool. DOOM needs per-channel replacement or equivalent voice management."
position: 18432
---
Removed per-channel replacement loop from note_on(). Notes stack polyphonically, ADSR handles eventual decay.

Result: Hit MAX_N=128 immediately. With 4072 notes and no replacement, ADSR couldn't free voices fast enough. Most of the song's notes silently dropped after first 128. DOOM needs per-channel replacement or equivalent voice management — pure polyphony doesn't work.

Why discarded: MAX_N overflow proves DOOM MUS requires monophonic-per-channel behavior (or at least voice limit enforcement).