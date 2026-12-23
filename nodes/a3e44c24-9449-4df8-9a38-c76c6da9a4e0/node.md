---
id: "a3e44c24-9449-4df8-9a38-c76c6da9a4e0"
name: "Voice loop break kills all voices"
micro_summary: "3x break in voice loop killed all voices when any note died. Changed to continue. Fixed, still distorted."
status: "discarded"
see_also: []
scope: "Inner voice rendering loop used break instead of continue when notes died. Three locations: envelope decay death, non-looping sample end. When any note died, break exited the entire for-loop, silencing all remaining voices for that sample."
discard_reason: "break→continue fix correct but E1M2 still distorted. Not the root cause."
position: 2048
---
Three break statements in inner voice loop: (1) eg<=0.001 death, (2) non-loop sample end, (3) in note-on release trigger. Changed breaks to continue so remaining voices still render. Still distorted — not the root cause. test_scale never hit this bug because it uses note_off_all() between notes, not overlapping polyphony.