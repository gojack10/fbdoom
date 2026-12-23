---
id: "9c18ef89-df24-44de-8a98-2125b5e6e01e"
name: "Header Skip"
micro_summary: "Was the 8-byte header assumption wrong for DS lumps?"
status: "discarded"
see_also: []
scope: "Was the 8-byte header assumption wrong for DS lumps?"
discard_reason: "Fixed: DS lumps have no 8-byte header. Hex dump shows DSPISTOL starts with raw PCM bytes (03 00 11 2b...) not a rate=11025 header (11 2b 00 00). Removed +8 offset in load_sound_data."
position: 1024
---
Assumed DS lumps have 8-byte header (rate[4]+count[4]) like standard DOOM sound format. Skipped first 8 bytes in load_sound_data. Hex dump of DSPISTOL shows first bytes are 03 00 11 2b 1d 16 00 00 7e 7e... — not a rate=11025 header (would be 11 2b 00 00). DS lumps are raw PCM from byte 0. Fixed by removing the +8 offset.