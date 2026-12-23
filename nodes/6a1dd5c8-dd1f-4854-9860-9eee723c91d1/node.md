---
id: "6a1dd5c8-dd1f-4854-9860-9eee723c91d1"
name: "vel=0 NOTEON is DOOM's implicit note-off"
micro_summary: "Ch9 has NOTEON with vel=0 at regular intervals — DOOM's implicit note termination. Parser bug prevents conversion to type 0x80 (NOTEOFF). Renderer ignores vel=0 events."
status: "resolved"
see_also: []
scope: "Ch9 has NOTEON with vel=0 at regular intervals — DOOM's implicit note termination. Parser bug prevents conversion to type 0x80 (NOTEOFF). Renderer ignores vel=0 events."
position: 2048
---
Ch9 has NOTEON events with vel=0 at regular intervals (ticks 383, 414, 447, 474...). These are DOOM's implicit note-offs — the standard MIDI convention of NOTEON with velocity 0 = NOTEOFF.

Parser bug: the condition `m[pos-2]==0` checks the channel byte (from 0x90 status), not the velocity byte. For channel 9, this is always false (9≠0), so vel=0 events stay as type 0x90 instead of being converted to type 0x80.

Fix: check ev[ce].param2==0 in the renderer event loop to treat vel=0 NOTEON as note-off. Also fixed note_off() to match channel+note combo (not just note number alone), preventing cross-channel note killing.

This was critical for ch9 which uses vel=0 extensively for staccato note shaping. Other channels (0-4) have no vel=0 events — they rely on CC7 fading to 0 instead.