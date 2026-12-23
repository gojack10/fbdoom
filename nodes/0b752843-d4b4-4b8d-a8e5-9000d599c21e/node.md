---
id: "0b752843-d4b4-4b8d-a8e5-9000d599c21e"
name: "KeyRange single-note encoding"
micro_summary: "SC-55 SF2 stores keyRange generator as single-note val=note_number, not as packed (key_lo<<8)|key_hi. The original analysis was correct. A subsequent attempt to reinterpret as packed encoding was wrong and was reverted. Current code: key_lo=val, key_hi=val."
status: "discarded"
see_also: []
scope: "SC-55 SF2 stores keyRange generator as single-note val=note_number, not as packed (key_lo<<8)|key_hi. The original analysis was correct. A subsequent attempt to reinterpret as packed encoding was wrong and was reverted. Current code: key_lo=val, key_hi=val."
discard_reason: "Confirmed: SC-55 uses single-note keyRange [val,val], not packed (lo<<8)|hi. The original analysis was correct. The subsequent \"packed encoding correction\" (key_lo=val>>8, key_hi=val&0xFF) was wrong and turned all values into [0,N] ranges. Reverted in sf2_loader.c: key_lo=val, key_hi=val."
position: 3072
---
Confirmed: SC-55 uses single-note keyRange [val,val]. The original analysis was correct; a subsequent attempt to reinterpret as packed encoding was wrong and reverted. Current code: key_lo=val, key_hi=val.