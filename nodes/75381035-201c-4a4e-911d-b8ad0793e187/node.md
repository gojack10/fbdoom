---
id: "75381035-201c-4a4e-911d-b8ad0793e187"
name: "doom requires `&` to survive ssh disconnect"
micro_summary: "Starting doom via ssh without backgrounding (&amp;) causes the process to die when the ssh session ends (timeout or disconnect). Audio stops, game is dead even though surfaceflinger is stopped and framebuffer is ready."
status: "resolved"
see_also: []
scope: "Starting doom via ssh without backgrounding (&amp;) causes the process to die when the ssh session ends (timeout or disconnect). Audio stops, game is dead even though surfaceflinger is stopped and framebuffer is ready."
position: 1024
---
Without &: doom starts, renders to framebuffer, plays audio. When ssh session ends (timeout after 5s), doom process dies. User hears brief audio then silence — game is dead.

With &: doom starts in background, survives ssh disconnect. Runs persistently on device.

Correct start sequence (separate commands, no && or ;):
1. ssh root@<phone-ip> "stop surfaceflinger"
2. ssh root@<phone-ip> "/data/local/bin/doom -iwad /data/local/bin/DOOM.wad &"

surfaceflinger must be stopped BEFORE doom starts (doom writes directly to /dev/graphics/fb0). Commands must be separate ssh invocations — chaining with && or ; causes timing issues where doom starts before surfaceflinger fully stops.