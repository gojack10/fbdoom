---
id: "2c9d6965-d415-43e8-9831-661f21e2dc9c"
name: "Doom Display Not Showing After stop surfaceflinger"
micro_summary: "After stopping surfaceflinger and starting doom, display sometimes stays frozen on last lockscreen frame even though doom is running (audio plays). Backlight brightness is 10/255 by default. Setting to 255 helps but the frozen frame issue is separate — LCD panel may need explicit enable or surfaceflinger's overlay layer isn't released. Working now after brightness fix, but root cause not determined."
status: "resolved"
see_also: []
scope: "After stopping surfaceflinger and starting doom, display sometimes stays frozen on last lockscreen frame even though doom is running (audio plays). Backlight brightness is 10/255 by default. Setting to 255 helps but the frozen frame issue is separate — LCD panel may need explicit enable or surfaceflinger's overlay layer isn't released. Working now after brightness fix, but root cause not determined."
position: 5120
---
## Root Cause: s3cfb window power for fb0 is OFF after surfaceflinger stops

surfaceflinger switches to fb2/fb3 for overlay composition and leaves fb0's window powered OFF. When surfaceflinger stops, fb0 stays off — doom writes to fb0 but the LCD shows fb2 (stale content from surfaceflinger).

### Diagnosis (2026-05-25)

Probed lowest level:
- fb0 is the only mappable framebuffer (fb3 mmap fails EINVAL — virtual overlay)
- `cat /sys/devices/platform/s3cfb/win_power` shows `[fb0] off`, `[fb2] on` after surfaceflinger stops
- `echo "[fb0] on" > /sys/devices/platform/s3cfb/win_power` makes doom display appear
- Color probe (magenta→green) confirmed fb0 writing reaches LCD only when window is ON

### Fix

Added to `I_InitGraphics()` in `i_fb_video.c`:
```c
FILE *wp = fopen("/sys/devices/platform/s3cfb/win_power", "w");
if (wp) { fprintf(wp, "[fb0] on\n"); fclose(wp); }
```

Self-contained in doom's init — no shell script or external step needed. Restart sequence simplified from 5 steps (12s wait) to 3 steps (1s wait).

Commit: `4cccc53` on `gameplay/volume-sliders`, merged to `android-doom`.