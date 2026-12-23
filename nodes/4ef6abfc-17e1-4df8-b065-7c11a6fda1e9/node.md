---
id: "4ef6abfc-17e1-4df8-b065-7c11a6fda1e9"
name: "Agent Handoff"
micro_summary: "Per-session next-load entry. Crystallize-replaced at session end with the active node, blockers, and key warnings to load on next entry. Always uses [[Name|uuid]] for references."
status: "in_progress"
see_also: []
scope: "Per-session next-load entry. Crystallize-replaced at session end with the active node, blockers, and key warnings to load on next entry. Always uses [[Name|uuid]] for references."
position: 2048
---
## Agent Handoff — 2026-05-25

Required reading: see see_also field for the three mandatory startup nodes.

### DONE this session

**ROOT CAUSE FOUND — inconsistent display:** s3cfb window power for fb0 stays OFF after surfaceflinger stops. surfaceflinger switches to fb2/fb3 for overlay composition, leaves fb0 off. doom writes to fb0 but LCD shows stale fb2 content. **Fix:** `I_InitGraphics()` now writes `[fb0] on` to `/sys/devices/platform/s3cfb/win_power`. Self-contained in doom — no shell script needed.

**SFX volume fixes (2 commits):**
- Per-channel gain 128→256: correct 8→16 bit scaling. int32 accumulator + soft-clipper handle multi-channel summing.
- Player-origin sounds (weapon fire, pickups) were vol=9, distant sounds (monsters) vol=127. Now both use 127 — slider handled by global `sfx_volume` in mixer.

**Restart sequence simplified:** 3-step flow (kill+stop surfaceflinger → sleep 1 → launch doom). The old 12-second wait is no longer needed since the s3cfb fix is in doom's code.

### NEXT (next agent)

Attack [Reposition strafe buttons](../ee79d52d-8698-4827-9867-da8e74fce583/node.md) — Move strafe buttons down to same row as joystick. Simple coordinate change, no dependencies.

### Blockers

None. All fixes deployed and merged to android-doom.

### Key warnings (read source nodes for details)
- FluidSynth + SC-55.SF2 still loaded at startup (10MB RAM) — unused since offline pre-render, candidate for removal
- Audio may stall under memory pressure (enobufs) — doom uses ~336MB RSS with only ~3MB free
- Follow Agent Conventions for restarting doom: 3 separate tool calls, no && chains, 1s wait
- Backlight may drop to 0 from device sleep — check before display debugging
- master_gain 1.0 with soft-clipper handles peaks — do NOT revert to 0.5 unless clipping is audible
- fb0 window power fix is in code — no need to manually enable from shell

### Branch state
`android-doom` — HEAD includes all fixes (sfx volume, display, volume sliders, map button, Y menu). `gameplay/volume-sliders` merged (fast-forward).