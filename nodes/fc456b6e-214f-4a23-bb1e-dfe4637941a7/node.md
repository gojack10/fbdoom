---
id: "fc456b6e-214f-4a23-bb1e-dfe4637941a7"
name: "Fix map button"
micro_summary: "Map button does nothing when pressed. Wire it to toggle automap overlay (AM_Start/AM_Stop in Doom). Identify key mapping required in input layer."
status: "resolved"
see_also: []
scope: "Map button does nothing when pressed. Wire it to toggle automap overlay (AM_Start/AM_Stop in Doom). Identify key mapping required in input layer."
position: 5120
---
## Fix

MAP button sent ASCII 'm' (109) but DOOM's automap expects KEY_TAB (9). Changed key mapping in both i_fb_video.c and i_sdl_video.c from `'m'` to `KEY_TAB`.

## Verification

Automap now toggles when pressing the MAP button. Verified on device after commit 7f355e9.