---
id: "1cb72936-2609-4336-8550-8352255935f4"
name: "malloc + stride back buffer"
micro_summary: "malloc + finfo.line_length stride indexing → SIGSEGV at I_FinishUpdate:734. Learned: 2D array avoids heap overflow."
status: "discarded"
see_also: []
scope: "Second attempt at double buffering: allocated a flat malloc buffer and indexed with finfo.line_length stride math. Crashed with SIGSEGV."
discard_reason: "malloc + finfo.line_length stride indexing caused SIGSEGV heap overflow. 2D array approach is the correct fix."
position: 2048
---
Attempted to allocate an offscreen buffer via `calloc(FB_WIDTH * FB_HEIGHT, sizeof(uint32_t))` and draw to it using the same stride math as the framebuffer: `fbp + y * finfo.line_length + x * 4`.

**Why it crashed**: The stride math (`finfo.line_length` = 1920 bytes) indexes by byte offset, but `fb_back` is a flat `uint32_t*` array. `fb_back + y * 1920 + x * 4` went past the allocated heap (only 480 * 800 * 4 = 1,536,000 bytes). Tombstone showed SIGSEGV at `0x40c64e08`, decoded by ndk-stack to `I_FinishUpdate:734`.

**Key lesson**: 2D array (`fb_back[800][480]`) is simpler than pointer arithmetic — no stride math, no heap overflow risk. The parent Double Buffering node's resolved approach uses this.