---
id: "394329c0-725a-4d79-a81e-9e8da81400a3"
name: "TTF downsample to bitmap"
micro_summary: "TTF→PNG→8×16 bitmap loses all curves/diagonals. Learned: native bitmap font beats conversion."
status: "discarded"
see_also: []
scope: "Rendered TTF font to a high-res PNG with Python PIL, then downsampled to 8×16 bitmap for injection. PNG perfect, C rendering bad."
discard_reason: "TTF→PNG→8×16 conversion is inherently lossy. Native bitmap font at target resolution is the correct approach."
position: 2048
---
Generated a smooth anti-aliased TTF glyph at 20×40 pixels using Python PIL (`/tmp/font_png.py`), then downsampled to 8×16 1-bit bitmap for injection into the C font array. The PNG output looked perfect in an image viewer.

**Why it didn't work**: The downsampling step from 20×40 (with anti-aliasing) to 8×16 (1-bit-per-pixel) is inherently lossy. Curves lose their shape, diagonals become stair-stepped, and the anti-aliasing that made the PNG look good gets quantized away. No amount of tuning or dithering recovers the original quality.

**Key lesson**: A bitmap font designed natively for the target resolution beats any TTF→bitmap conversion. A real 8×16 glyph (like the parent Terminus Font node) is hand-tuned for readability at that exact size.