---
id: "e4f9716f-be06-4924-9728-6f8dad6d99a9"
name: "Timing / Skipped Beat Fix"
micro_summary: "Two timing bugs in pre_render_song: (1) buffer overflow — batch_samples > MUSIC_RENDER_BUF_SIZE silently dropped excess samples; (2) early loop exit — outer loop condition while(cur_ev < num_events) stopped before all ticks rendered. Both fixed with multi-pass render loop and while(cur_tk < num_ticks)."
status: "resolved"
see_also: []
scope: "Two timing bugs in pre_render_song: (1) buffer overflow — batch_samples > MUSIC_RENDER_BUF_SIZE silently dropped excess samples; (2) early loop exit — outer loop condition while(cur_ev < num_events) stopped before all ticks rendered. Both fixed with multi-pass render loop and while(cur_tk < num_ticks)."
position: 5120
---
## 2026-05-22 — two timing bugs in pre_render_song

Bug 1 — Buffer overflow: When batch_samples exceeded MUSIC_RENDER_BUF_SIZE (32768), the render call was capped: `int buf_size = batch_samples < MUSIC_RENDER_BUF_SIZE ? batch_samples : MUSIC_RENDER_BUF_SIZE;` Excess samples were silently dropped, causing skipped beats.

Bug 2 — Early loop exit: The outer loop condition was `while (cur_ev < num_events)`. After processing the last MIDI event, cur_ev reached num_events and the loop exited — even if remaining ticks still needed rendering. Trailing notes were cut off.

Both fixed in the production code (i_android_music.c) and bench_prerender.c.