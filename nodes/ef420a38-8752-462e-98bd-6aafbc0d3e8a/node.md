---
id: "ef420a38-8752-462e-98bd-6aafbc0d3e8a"
name: "Transition detect + periodic clear every 60 frames"
micro_summary: "Detect state transitions by comparing pixel change rate frame-to-frame. Clear screens[0] only when Doom goes from not rendering (0% changed) to heavy rendering (&gt;80% changed). Also periodic flush every 60 frames."
status: "discarded"
see_also: []
scope: "Detect state transitions by comparing pixel change rate frame-to-frame. Clear screens[0] only when Doom goes from not rendering (0% changed) to heavy rendering (&gt;80% changed). Also periodic flush every 60 frames."
discard_reason: "User rejected: periodic clear causes visible flash to black every ~2 seconds. \"No flash, should look like native natural fbdoom.\" Any approach that zeros screens[0] will flash because Doom doesn't cover full screen each frame."
position: 3072
---
WHY: detect menu→gameplay transitions (0%→98% pixel change) and clear screens[0] only at those points. Also periodic flush every 60 frames to break stale accumulation.
Implementation: compare screens[0] before/after Doom render, track changed pixel count. Clear on transition or every 60 frames.
Result: user rejected. "Hell no this is fucked up there should be no flash it should look like native natural fbdoom." Periodic clear causes visible flash to black every ~2 seconds.
Discard: any approach that periodically zeros screens[0] will flash because Doom doesn't cover the full screen each frame.