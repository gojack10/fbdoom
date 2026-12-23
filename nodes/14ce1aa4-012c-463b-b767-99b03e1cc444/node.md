---
id: "14ce1aa4-012c-463b-b767-99b03e1cc444"
name: "Controller Event Handling Fix"
micro_summary: "pre_render_song only processed CC7 volume — all other MIDI controllers (modulation, pan, expression, sustain, reverb, chorus, all-notes-off, etc.) were silently dropped. Fix: pass all controller events through fluid_synth_cc()."
status: "resolved"
see_also: []
scope: "pre_render_song only processed CC7 volume — all other MIDI controllers (modulation, pan, expression, sustain, reverb, chorus, all-notes-off, etc.) were silently dropped. Fix: pass all controller events through fluid_synth_cc()."
position: 4096
---
## 2026-05-22 — controller event filtering

pre_render_song only processed MIDI controller change events for CC7 (volume). All other controller events (modulation, pan, expression, sustain pedal, reverb, chorus, all-notes-off, etc.) were silently dropped.

DOOM MUS files use controllers for dynamics and note management — dropping them may cause incorrect note behavior or missing dynamics.

Fix: pass all MIDI controller events through fluid_synth_cc() instead of filtering only CC7. The fix is in the pre_render_song event loop.