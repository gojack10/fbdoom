---
id: "a6ffb59a-f14b-4b94-a1e0-5a905ed23249"
name: "FluidSynth music"
micro_summary: "Build-time render engine only. All songs pre-rendered on desktop via fluidsynth CLI at 44100Hz poly=128 → mono PCM. No longer used at runtime — candidate for binary removal."
status: "in_progress"
see_also: []
scope: "Build-time render engine only. FluidSynth 2.5.4 used on desktop via fluidsynth CLI for pre-rendering. All songs rendered at 44100Hz poly=128 with SC-55.SF2 → mono PCM. No longer active at runtime — candidate for binary removal."
position: 6144
---
## 2026-05-24 — Now build-time only

FluidSynth is no longer used at runtime for music rendering. All songs are pre-rendered at build time via fluidsynth CLI on desktop and loaded as raw PCM files.

The FluidSynth library + SC-55.SF2 (10MB) are still linked/loaded at startup but unused during gameplay. Candidate for removal — see [Strip FluidSynth from binary](../5f6d847c-3192-434a-bcaa-003152c96480/node.md) child under Offline Pre-render Strategy.