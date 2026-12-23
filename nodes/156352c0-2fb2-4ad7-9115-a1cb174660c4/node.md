---
id: "156352c0-2fb2-4ad7-9115-a1cb174660c4"
name: "SurfaceFlinger interaction"
micro_summary: "Does starting surfaceflinger after doom is running affect the PCM device? mDevices may change when surfaceflinger restarts, closing the PCM."
status: "discarded"
see_also: []
scope: "Does starting surfaceflinger after doom is running affect the PCM device? mDevices may change when surfaceflinger restarts, closing the PCM."
discard_reason: "Incorrect hypothesis. Audio drop was NOT caused by SurfaceFlinger restarting or changing device routing. Root cause was mixer timing (sleep too long) + wrong stream type (ALARM routes to earpiece). SurfaceFlinger was stopped before doom runs and never restarted during gameplay."
position: 1024
---
