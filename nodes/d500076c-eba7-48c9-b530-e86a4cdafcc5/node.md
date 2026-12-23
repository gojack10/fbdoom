---
id: "d500076c-eba7-48c9-b530-e86a4cdafcc5"
name: "Preserve-last-frame screens[0] restore"
micro_summary: "Save screens[0] to screens_last after Doom renders, restore screens_last→screens[0] at start of next frame. Unwritten pixels keep previous frame's content instead of stale garbage."
status: "discarded"
see_also: []
scope: "Save screens[0] to screens_last after Doom renders, restore screens_last→screens[0] at start of next frame. Unwritten pixels keep previous frame's content instead of stale garbage."
discard_reason: "Bootstrap cascade: screens_last starts as zeros (BSS). Restore zeros → Doom renders on zeros → save mostly-dark frame → next frame restores dark → permanent dark screen. Cannot bootstrap from nothing."
position: 2048
---
WHY: preserve last frame's content so Doom renders on top of correct background instead of stale garbage.
Implementation: static byte screens_last[64000], memcpy in I_StartFrame to restore, save in I_FinishUpdate.
Result: permanent dark screen. Bootstrap problem — screens_last starts as zeros (BSS). Frame 1: restore zeros → Doom renders 8-61% on zeros → save mostly-dark frame. Frame 2+: restore dark → Doom writes few pixels → stays dark. Cascade from zero initialization, can't recover.
Discard: preserve approach needs a non-zero starting point. Doom's own initialization doesn't provide one.