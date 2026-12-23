---
id: "bc65235b-b59b-4ec5-9f8f-9fcac8f6b254"
name: "Silence buffer fill → display blanks"
micro_summary: "Wrote 65536 bytes of silence to AudioTrack buffer to prevent audioflinger standby. The blocking fn_write call delayed framebuffer initialization — display went blank. Audio worked but screen didn't show game."
status: "discarded"
see_also: []
scope: "Wrote 65536 bytes of silence to AudioTrack buffer to prevent audioflinger standby. The blocking fn_write call delayed framebuffer initialization — display went blank. Audio worked but screen didn't show game."
discard_reason: "Silence buffer fill kept AudioTrack buffer primed but blocking fn_write call delayed framebuffer initialization — display went blank"
position: 3072
---
