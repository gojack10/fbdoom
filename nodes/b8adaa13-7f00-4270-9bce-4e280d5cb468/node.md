---
id: "b8adaa13-7f00-4270-9bce-4e280d5cb468"
name: "Zero-clear screens[0] in I_StartFrame"
micro_summary: "Add memset(screens[0], 0, SCREENWIDTH*SCREENHEIGHT) at top of I_StartFrame to clear Doom's internal screen before rendering each frame."
status: "discarded"
see_also: []
scope: "Add memset(screens[0], 0, SCREENWIDTH*SCREENHEIGHT) at top of I_StartFrame to clear Doom's internal screen before rendering each frame."
discard_reason: "Doom only writes 8-61% of pixels per frame. Zero-clear leaves 39-92% as palette index 0 (near-black). Game goes super dark — only sprites and some walls visible on black background."
position: 1024
---
WHY: if Doom doesn't write every pixel, clearing to zero eliminates stale content in unwritten regions.
Result: game went super dark. Doom only writes 8-61% of pixels, so 39-92% stayed as palette index 0 (near-black). Could see bright pixels (sprites, some walls) moving but background was black.
Discard: zero-clear assumes Doom writes most pixels. It doesn't — the unwritten majority becomes visible as black.