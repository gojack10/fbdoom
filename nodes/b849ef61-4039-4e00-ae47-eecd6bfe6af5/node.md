---
id: "b849ef61-4039-4e00-ae47-eecd6bfe6af5"
name: "Framebuffer & display"
micro_summary: "Display subsystem facts for the Fascinate. Resolution, pixel format, driver name, framebuffer device path, and the virtual-vs-visible region question that confused us early."
status: "resolved"
see_also: []
scope: "Display subsystem facts for the Fascinate. Resolution, pixel format, driver name, framebuffer device path, and the virtual-vs-visible region question that confused us early."
warnings: "Pixel format is ARGB8888, not BGRA8888 or RGBA8888. The alpha byte must be 0xFF; writing 0x00 leaves everything transparent and the underlying framebuffer content shows through, which looks like \"everything is blue\" because the previous content was blue.\nFramebuffer device path is `/dev/graphics/fb0` on Android, not `/dev/fb0`. The Linux convention path does not exist on this device.\nvirtual_height=5600 is misleading — the visible region IS y=0–799 with yoffset=0. Do not assume the visible region starts somewhere in the middle of the virtual buffer. fbtest probe confirmed direct mapping."
position: 1024
---
- **Resolution**: 480×800 portrait, 32bpp
- **Pixel format**: ARGB8888 (alpha in high byte). Reported via `vinfo` as `r=16/8 g=8/8 b=0/8`. Not BGRA8888, not RGBA8888.
- **Driver**: `s3cfb` (Samsung)
- **Framebuffer device**: `/dev/graphics/fb0` (Android path) — NOT `/dev/fb0`.
- **Stride**: 1920 bytes (480 × 4)
- **Virtual buffer height**: 5600 (seven 800-line pages for double/triple buffering). Misleading. `yoffset` is 0; the **visible region IS y=0–799**. Confirmed via fbtest probe that drew distinct colored bands per 100-line group and observed exactly bands 0–7 on screen.