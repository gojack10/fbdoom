---
id: "50f7c552-1731-4410-ab20-fba0b04ebacb"
name: "Skip ALL PGM changes (MUS header only)"
micro_summary: "Ignore all MIDI PGM events, trust MUS header instrument assignments only. Test whether MUS→MIDI PGM conversion scrambles channel mapping."
status: "discarded"
see_also: []
scope: "Ignore all MIDI PGM events, trust MUS header instrument assignments only. Test whether MUS→MIDI PGM conversion scrambles channel mapping."
discard_reason: "Sounded worse than H3 — MUS score PGM events are needed for correct instrument assignments. Only ch9 PGM=0 is wrong, not all PGM events."
position: 3072
---
Ignored all MIDI program change events (type 0xC0), trusted MUS header instrument assignments only (ch0=6, ch1=37, ch2=48, ch3=51, ch4=81).

Result: Sounded WORSE than H3. The MUS score's PGM events are needed — they contain correct instrument assignments for most channels. The header-only approach lost the channel-specific instrument tuning that DOOM's composer intended.

Why discarded: PGM events from MUS score are correct for most channels. Only ch9 PGM=0 is wrong (garbage sample). Selective protection (H3) beats blanket ignoring (H4).