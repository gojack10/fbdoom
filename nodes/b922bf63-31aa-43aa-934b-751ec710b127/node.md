---
id: "b922bf63-31aa-43aa-934b-751ec710b127"
name: "Stale framebuffer content persists"
micro_summary: "Pre-existing bug: old framebuffer pixels persist across frames — menu text visible in gameplay, gun sprite frames don't clear"
status: "in_progress"
see_also: []
scope: "Pre-existing bug: old framebuffer pixels persist across frames — menu text visible in gameplay, gun sprite frames don't clear"
position: 6144
---
Pre-existing rendering bug discovered during session. Confirmed present in .final-20260520230344 build (not caused by session changes).

Symptoms:
- Menu text/options visible during e1M1 gameplay
- Gun sprite frames persist after shooting

Confirmed: I_FinishUpdate identical between working and broken builds. screens[0] allocation correct via I_AllocLow. colors32[] palette lookup appears correct.

Hypothesis: doom column renderer doesn't draw every pixel each frame, and fb_back is never zeroed before rendering. Old pixels in uncleared regions persist.

Unexecuted probe: memset(fb_back, 0, FB_HEIGHT*FB_WIDTH*4) at top of I_FinishUpdate().

---

### 2026-05-22 07:47 UTC

### 2026-05-22 — Root cause identified via pixel-diff probe

Doom writes only 8-61% of pixels per frame (quantified by child [Pixel-diff probe: Doom writes 8–61%/frame](../a090371c-835b-4392-b764-8130afbed2e3/node.md)). Old content in unwritten regions persists across frames. Three fix attempts failed — read the three discarded children under the pixel-diff probe for why each approach doesn't work.

The pre-existing bug (menu text, gun frames) is inherent to Doom's column renderer. Not fixable without modifying Doom's own rendering code (d_main.c / r_*.c).

SEPARATE ISSUE: the major rendering artifact (everything duplicated) was caused by R_CheckBBox distance rejection commits, not this bug. See sibling under fbdoom Port.