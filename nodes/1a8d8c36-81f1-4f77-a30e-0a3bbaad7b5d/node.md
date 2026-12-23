---
id: "1a8d8c36-81f1-4f77-a30e-0a3bbaad7b5d"
name: "Terminus Font"
micro_summary: "BDF-parsed Terminus 8×16 replaces garbled bitmap font via BDF injection."
status: "in_progress"
see_also: []
scope: "Replaced garbled hand-typed bitmap font with Terminus 8x16 on Android framebuffer. BDF parsed from ter-u16n.bdf, injected via Python generator. Multiple discarded approaches before landing on Terminus."
position: 3072
---
Parsed `ter-u16n.bdf` (Terminus font, designed for 8×16 pixel grid) with a Python BDF parser at `/tmp/gen_font.py`. Injected the 96×16 glyph array into `tty_font[]` in `i_fb_video.c`. Terminus is purpose-built for small pixel sizes — no anti-aliasing, no curves to distort. Each glyph is hand-tuned for readability at 8×16.

WHY: A real 8×16 bitmap font designed for terminal use beats hand-typed arrays and TTF downsampling. Terminus is the standard for embedded/retro terminal rendering.

The SDL font test program (`/tmp/fonttest.c`) was a diagnostic tool, not a discarded approach — it confirmed the PNG rendered perfectly while C rendering was broken, isolating the issue to font data quality.