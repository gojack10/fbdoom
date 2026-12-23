---
id: "80f384b1-8c42-4d7a-bebe-8fdb3fe48f32"
name: "Android FB backend"
micro_summary: "Linux-framebuffer video backend at src/device/i_fb_video.c. mmaps /dev/graphics/fb0 (ARGB8888), reads evdev from event0 (touch) and event7 (keypad). Owns the on-screen joystick + button rendering and the debug terminal panel on Android."
status: "in_progress"
see_also: []
scope: "Linux-framebuffer video backend at src/device/i_fb_video.c. mmaps /dev/graphics/fb0 (ARGB8888), reads evdev from event0 (touch) and event7 (keypad). Owns the on-screen joystick + button rendering and the debug terminal panel on Android."
warnings: "Never re-enable the stdout/stderr pipe redirect in term_init() without installing a SIG_IGN handler for SIGPIPE. Doom writes to stdout via printf() — if the pipe's read end closes, the next printf() sends SIGPIPE and crashes the process. The I_TermLog() callback bridge is the correct path for capturing game events.\nNever use fprintf(stderr) or printf in Android backend init functions (I_InitSound, etc.) — doom runs headless on framebuffer with no connected terminal, so writes to stderr send SIGPIPE and crash the process. Use debug log file (/data/local/tmp/snd.log) instead."
position: 1024
---
Linux-framebuffer video backend at `src/device/i_fb_video.c`. mmaps the framebuffer device (see [Framebuffer & display](../b849ef61-4039-4e00-ae47-eecd6bfe6af5/node.md)) and writes ARGB8888 pixels directly. Reads evdev input from `/dev/input/event0` (touch) and `/dev/input/event7` (hardware keys); see [Input devices](../5ca48bd9-b036-498c-9cf0-9e97b9229184/node.md).

Owns the on-screen joystick + button rendering and the [Debug Terminal Panel](../6fddb5ef-d56c-487d-88d5-1184c8301371/node.md) on Android. Renders the Doom game viewport at the top (480×300 scaled from 320×200 — see the "320×200 → 480×300 scaling fix" child) with the controls + terminal in the lower portion.

Status: in_progress. Active follow-ups are [Open: Audio investigation](../6f139b02-fb81-4dca-8e9b-72082e121712/node.md) and [Open: Backward-movement bug verification](../17f55a55-54db-4ee3-a940-70ed995336d9/node.md).