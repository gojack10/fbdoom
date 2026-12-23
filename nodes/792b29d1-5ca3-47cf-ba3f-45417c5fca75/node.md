---
id: "792b29d1-5ca3-47cf-ba3f-45417c5fca75"
name: "Mac playback noise"
micro_summary: "Investigation closed. Custom renderer debugging completed — FluidSynth chosen as replacement. All child probes resolved or discarded."
status: "in_progress"
see_also: []
scope: "Investigation closed. Custom renderer debugging completed — FluidSynth chosen as replacement. MUS→MIDI conversion correct, all child probes resolved or discarded."
warnings: "Investigation closed. All child probes resolved or discarded. The custom renderer path is dead — do NOT reopen. Audio issues on the FluidSynth path are tracked under FluidSynth music → Device audio diagnosis."
position: 6144
---
Parent node for debugging E1M2 playback distortion. Investigation progressed through zone mapping fixes (OP41), event stream analysis (CC7 envelope, vel=0 note-off), and custom renderer probes (H1-H5). Culminated in FluidSynth ground truth: MUS→MIDI conversion correct, custom renderer is the bottleneck (hardcoded ADSR/LPF tables vs FluidSynth's full SF2 spec). Decision made: FluidSynth chosen over custom renderer rewrite. Full investigation closed.