---
id: "a4777561-772a-48f1-966a-e8e2e9380c0a"
name: "Clear fb_back with memset before each frame"
micro_summary: "Add memset(fb_back, 0, FB_HEIGHT*FB_WIDTH*4) at top of I_FinishUpdate() to zero back buffer before rendering"
status: "discarded"
see_also: []
scope: "Add memset(fb_back, 0, FB_HEIGHT*FB_WIDTH*4) at top of I_FinishUpdate() to zero back buffer before rendering"
discard_reason: "Stale content is in screens[0] (Doom's internal buffer), not fb_back. Viewport loop fully overwrites fb_back[y=0..299] from screens[0] each frame — clearing fb_back would not fix viewport stale content. Pixel-diff probe confirmed Doom writes only 8-61% of screens[0] pixels per frame."
position: 1024
---
Unexecuted probe. WHY: doom column renderer draws walls/floors/ceilings/things but doesn't clear every pixel. If fb_back retains old pixels from previous frames, they show through in regions not redrawn (e.g., menu→gameplay transition, sprite animation gaps).

Cost: ~1.9MB memset per frame (480×800×4 bytes). On Cortex-A8 this could be ~2-5ms overhead. Acceptable if it fixes the bug; reject if performance cost is too high.

---

### 2026-05-22 07:47 UTC

## 2026-05-22 — Ruled out by pixel-diff probe

The stale content is in screens[0] (Doom's internal buffer), not fb_back. The viewport loop fully overwrites fb_back[y=0..299] from screens[0] each frame. Clearing fb_back would not fix viewport stale content.

Pixel-diff probe confirmed: Doom writes only 8-61% of screens[0] pixels per frame. The unwritten regions retain old content → stale artifacts.