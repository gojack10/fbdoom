---
id: "94120f86-0c1d-4bfb-8132-8edbbafa43a1"
name: "keyRange packed encoding correction"
micro_summary: "THIS ANALYSIS WAS WRONG. The original single-note encoding analysis was correct — SC-55 DOES use single-note keyRange [val,val], not packed (lo<<8)|hi. The \"packed encoding correction\" (setting key_lo=val>>8, key_hi=val&0xFF) turned all values into [0,N] ranges, causing every zone to overlap and zone[0] to always win. Reverted to single-note encoding in this session."
status: "discarded"
see_also: []
scope: "THIS ANALYSIS WAS WRONG. The original single-note encoding analysis was correct — SC-55 DOES use single-note keyRange [val,val], not packed (lo<<8)|hi. The \"packed encoding correction\" (setting key_lo=val>>8, key_hi=val&0xFF) turned all values into [0,N] ranges, causing every zone to overlap and zone[0] to always win. Reverted to single-note encoding in this session."
discard_reason: "This analysis was WRONG. The original single-note encoding was correct — SC-55 uses [val,val] for keyRange, not packed (lo<<8)|hi. The packed assumption (key_lo=val>>8, key_hi=val&0xFF) turned all values into [0,N] ranges, causing every zone to overlap and zone[0] to always win. Reverted to single-note encoding in 2026-05-18 session."
position: 8192
---
This was a WRONG branch. Preserved as a terrain boundary: this analysis claimed SC-55 uses standard packed keyRange (lo<<8)|hi with lo=0 for all records, giving ranges [0,hi]. The 2026-05-18 session proved this was incorrect — SC-55 uses single-note keyRange [val,val]. The packed parsing was reverted.