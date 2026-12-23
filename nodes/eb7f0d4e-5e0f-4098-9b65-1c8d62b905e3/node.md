---
id: "eb7f0d4e-5e0f-4098-9b65-1c8d62b905e3"
name: "usleep vsync attempt"
micro_summary: "usleep(1000) doesn't align to vsync. Learned: raw fb needs offscreen buffer."
status: "discarded"
see_also: []
scope: "First attempt at fixing framebuffer flicker: add a 1ms delay at the end of I_FinishUpdate to approximate vsync."
discard_reason: "usleep(1000) doesn't sync to vsync — framebuffer write still happens mid-refresh, tearing persists. An offscreen buffer is required."
position: 1024
---
Added `usleep(1000)` (~1ms) before each frame in `I_FinishUpdate` to approximate vertical blank alignment.

**Why it doesn't work**: A 1ms fixed delay does not align to the display's 60Hz refresh cycle (16.67ms period). The framebuffer write happens at an uncontrolled phase of the refresh cycle, so tearing (visible scan lines) still occurs. Synchronizing to vsync requires either hardware ioctl (`FBIO_WAITFORVSYNC`, which is not available in the NDK libc headers on this device) or a proper double-buffering scheme.

**Key lesson**: Raw framebuffer writes require an offscreen buffer — no amount of timing fixes mid-frame tearing. The final solution was the parent Double Buffering node's approach with `fb_back[800][480]`.