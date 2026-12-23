---
id: "c8bbbd4d-c930-4dd2-8077-877c4ae9b8e0"
name: "Bit-order flip attempt"
micro_summary: "Bit-order flip (`1<<(7-col)`→`1<<col`) made glyphs worse. Learned: data quality, not bit order."
status: "discarded"
see_also: []
scope: "Tried fixing garbled font by changing bit order from `1<<(7-col)` to `1<<col`. Made rendering worse, not better."
discard_reason: "Bit-order flip made rendering worse, not better. The issue was font data quality, not bit-order convention."
position: 1024
---
Changed the font rendering loop from `1 << (7 - col)` to `1 << col` on the assumption that the font bitmap data was stored in a different bit order than the rendering code expected.

**Why it didn't work**: The glyphs became more garbled, not less. The bit order was never the issue — the rendering code (`tty_draw_char`) correctly uses the convention that bit 7 is the leftmost pixel. The problem was the font data itself being hand-typed and imprecise.

**Key lesson**: When font looks wrong, check the source data quality before the bit-order convention. The final solution was switching to a professionally designed bitmap font (Terminus) — see the parent Terminus Font node.