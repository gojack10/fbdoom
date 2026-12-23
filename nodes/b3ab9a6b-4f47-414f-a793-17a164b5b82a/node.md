---
id: "b3ab9a6b-4f47-414f-a793-17a164b5b82a"
name: "Audio drops after touch input"
micro_summary: "Audio works initially with ALARM stream, then stops after user interacts with touchscreen. PCM enters standby (mPcm=0x0, standby=1) while doom still runs. Sequence: audio plays with blank screen → tap → game appears → audio gone."
status: "in_progress"
see_also: []
scope: "Audio works initially with ALARM stream, then stops after user interacts with touchscreen. PCM enters standby (mPcm=0x0, standby=1) while doom still runs. Sequence: audio plays with blank screen → tap → game appears → audio gone."
position: 2048
---
## 2026-05-17 — Resolved: Audio drops after touch input

The audio drop was NOT caused by touch input, CPU starvation, or SurfaceFlinger interaction. Root cause was three independent bugs: mixer timing mismatch (sleep too long), wrong stream type (ALARM→earpiece), and mixer accumulation bug (single-channel only). All fixed this session. See children for individual root-cause analysis.