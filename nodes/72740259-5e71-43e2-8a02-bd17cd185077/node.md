---
id: "72740259-5e71-43e2-8a02-bd17cd185077"
name: "Volume staging"
micro_summary: "DEFERRED: MUSIC_MASTER_GAIN=2.0f but mixer master_gain=0.25f → net 0.5x gain. Moot until audio plays at all. The three SF2 bugs (byte offset, orig_key offset, keyRange encoding) are the open issues, not volume staging."
status: "deferred"
see_also: []
scope: "DEFERRED: MUSIC_MASTER_GAIN=2.0f but mixer master_gain=0.25f → net 0.5x gain. Moot until audio plays at all. The three SF2 bugs (byte offset, orig_key offset, keyRange encoding) are the open issues, not volume staging."
deferred_reason: "Volume staging is moot until audio plays correctly. The Android silence (byte offset bug) was resolved; the remaining issue (wrong timbres via nearest-orig_key) now has a fix applied but unverified."
position: 7168
---
DEFERRED: MUSIC_MASTER_GAIN=2.0f but mixer master_gain=0.25f → net 0.5x gain. Moot until audio plays at all. Root cause of wrong timbres (nearest-orig_key zone mapping) now identified and fix applied.