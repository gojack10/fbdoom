---
id: "493851b0-6ed0-43e7-96ae-8210c37c2570"
name: "320×200 → 480×300 scaling fix"
micro_summary: "Doom renders at native 320×200; we scale to 480×300 (1.5× both axes) to fill the top of the phone's 480×800 portrait screen. The naive `sx*3/2` math creates stripe gaps where every third source column gets only one destination pixel instead of two. Fix uses an every-other-source-pixel expansion that keeps the column width consistent."
status: "resolved"
see_also: []
scope: "Doom renders at native 320×200; we scale to 480×300 (1.5× both axes) to fill the top of the phone's 480×800 portrait screen. The naive `sx*3/2` math creates stripe gaps where every third source column gets only one destination pixel instead of two. Fix uses an every-other-source-pixel expansion that keeps the column width consistent."
position: 1024
---
Doom renders to its internal 320×200 framebuffer (`screens[0]`). We scale that to 480×300 to fill the top of the 480×800 portrait screen.

## The bug

Naive `dx = sx * 480 / 320` produces a stripe pattern. Trace:

```
sx=0 → dx=0    writes cols 0–1  (2 wide)
sx=1 → dx=1    writes cols 1–2  (2 wide, overwrites col 1)
sx=2 → dx=3    writes cols 3–4  (col 2 only got one pixel!)
sx=3 → dx=4    writes cols 4–5
sx=4 → dx=6    writes cols 6–7  (col 5 only got one pixel!)
```

Every third source column produces a 1-px destination column instead of 2-px. Result is visible vertical stripes / pixel gaps.

## The fix

Every-other-source-pixel expansion. Step through source columns and emit consistent destination widths matching the 1.5× ratio without leaving single-pixel runts. The scanning effect that was visible after the buttons were added disappeared with this fix.