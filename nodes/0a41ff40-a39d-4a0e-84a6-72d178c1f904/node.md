---
id: "0a41ff40-a39d-4a0e-84a6-72d178c1f904"
name: "Double Buffering"
micro_summary: "fb_back[800][480] + row-by-row memcpy kills framebuffer flicker. No stride math needed."
status: "in_progress"
see_also: []
scope: "Back buffer strategy to eliminate framebuffer flicker on raw Android framebuffer. Went through vsync delay, malloc+stride back buffer, finally landed on fb_back[800][480] 2D array + row-by-row memcpy."
position: 2048
---
Draw all rendering (game viewport, terminal, joystick, buttons) to a static `fb_back[800][480]` uint32_t array. No stride math — simple 2D indexing `fb_back[y][x]`. In `I_FinishUpdate`, copy each row to the framebuffer via `memcpy(fbp + y * stride, fb_back[y], 480 * 4)`. This prevents mid-frame scan lines because the framebuffer is only written once per frame, atomically per row.

WHY: Raw framebuffer writes during display refresh cause visible tearing. An offscreen buffer + atomic copy eliminates flicker. 2D array over malloc avoids out-of-bounds stride math.