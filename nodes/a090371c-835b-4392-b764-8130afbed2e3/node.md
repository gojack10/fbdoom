---
id: "a090371c-835b-4392-b764-8130afbed2e3"
name: "Pixel-diff probe: Doom writes 8–61%/frame"
micro_summary: "Quantitative probe: snapshot screens[0] before Doom renders (I_StartFrame), diff after render (I_FinishUpdate), count unchanged pixels out of 64,000."
status: "in_progress"
see_also: []
scope: "Quantitative probe: snapshot screens[0] before Doom renders (I_StartFrame), diff after render (I_FinishUpdate), count unchanged pixels out of 64,000."
position: 2048
---
screens_prev = memcpy in I_StartFrame, then loop compare in I_FinishUpdate. Results:
- Frame 1 (menu→gameplay): 1,376/64,000 unchanged (2.1%) — Doom wrote 98%
- Frames 2-5: 64,000/64,000 unchanged (100%) — Doom skipped rendering entirely
- Frame 60: 100% unchanged (skipped)
- Frame 120: 51% unchanged — active gameplay, Doom wrote ~half
- Frame 180: 90.7% unchanged — standing still, Doom wrote ~10%
- Frame 240: 38.6% unchanged — moving/shooting, Doom wrote ~61%
- Frame 300-360: 91-92% unchanged — minimal rendering

Conclusion: Doom's column renderer doesn't guarantee every pixel each frame. Unwritten regions retain old content → stale framebuffer artifacts. Range: 8-61% of pixels written per frame depending on scene activity.