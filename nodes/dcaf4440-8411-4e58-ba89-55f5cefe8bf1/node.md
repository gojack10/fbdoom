---
id: "dcaf4440-8411-4e58-ba89-55f5cefe8bf1"
name: "Internal 480×800 substrate parity"
micro_summary: "Architectural decision for the Mac SDL backend. Render to an internal 480×800 framebuffer matching the phone exactly per-pixel, then scale that buffer to the visible SDL window (640×1067). Means: visual bugs (button rendering glitches, font waterfalls, scaling stripes, color format issues) reproduce on Mac in the dev loop without needing a device round-trip."
status: "resolved"
see_also: []
scope: "Architectural decision for the Mac SDL backend. Render to an internal 480×800 framebuffer matching the phone exactly per-pixel, then scale that buffer to the visible SDL window (640×1067). Means: visual bugs (button rendering glitches, font waterfalls, scaling stripes, color format issues) reproduce on Mac in the dev loop without needing a device round-trip."
position: 1024
---
The Mac SDL backend allocates a 480×800 ARGB8888 buffer internally that matches the phone's framebuffer exactly per-pixel. Game rendering, joystick rendering, button rendering, terminal rendering — all draw into this internal buffer using the same coordinates and pixel formats the Android backend uses. Only the final present step (SDL_BlitScaled to the visible 640×1067 window) differs from Android.

**Why this matters**: visual bugs reproduce on Mac. Examples that would have required device round-trips otherwise:
- The 320×200 → 480×300 scaling stripe gaps showed up identically on both backends.
- Button hit-test rotation bugs reproduce because the touch-coord mapping is shared.
- Font waterfall from wrong patch column stride showed up the same way.
- Color format issues (ARGB vs BGRA) — the Mac uses ARGB internally even though SDL2 could accept other formats, specifically so this category of bug reproduces.

The substrate-parity decision adds maybe 50 lines of code (allocate the buffer, render into it, blit at end) and probably saved a dozen device-cycle iterations across the session.