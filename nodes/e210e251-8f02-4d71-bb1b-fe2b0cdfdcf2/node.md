---
id: "e210e251-8f02-4d71-bb1b-fe2b0cdfdcf2"
name: "On-demand sample loading"
micro_summary: "RESOLVED: shdr start/end are BYTE offsets into smpl chunk, not 16-bit sample counts. Loader did start*2 → wrong file position → for most samples, garbage shdr fields → (end-start)*2 = hundreds of MB → malloc fails on device → NULL → silence. Fixed: use start directly as byte offset. 635/683 valid with byte offset vs 552/683 with sample offset. Committed in a70c063."
status: "in_progress"
see_also: []
scope: "RESOLVED: shdr start/end are BYTE offsets into smpl chunk, not 16-bit sample counts. Loader did start*2 → wrong file position → for most samples, garbage shdr fields → (end-start)*2 = hundreds of MB → malloc fails on device → NULL → silence. Fixed: use start directly as byte offset. 635/683 valid with byte offset vs 552/683 with sample offset. Committed in a70c063."
warnings: "Migration review: cloud status resolved had no authored content; original status remains in source history."
position: 2048
---
