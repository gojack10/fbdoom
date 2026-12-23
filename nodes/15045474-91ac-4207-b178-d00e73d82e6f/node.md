---
id: "15045474-91ac-4207-b178-d00e73d82e6f"
name: "Custom renderer rewrite"
micro_summary: "Rewrite sf2_loader.c + renderer to implement full SF2 spec generators and modulators. Pros: smaller binary, full control, no external dependency. Cons: significant work, risk of missing edge cases FluidSynth handles, need to parse all SF2 generators/modulators."
status: "discarded"
see_also: []
scope: "Rewrite sf2_loader.c + renderer to implement full SF2 spec generators and modulators. Pros: smaller binary, full control, no external dependency. Cons: significant work, risk of missing edge cases FluidSynth handles, need to parse all SF2 generators/modulators."
discard_reason: "FluidSynth integration chosen instead. Custom renderer can't match SF2 spec processing (hardcoded ADSR/LPF tables vs full generators/modulators/envelopes). FluidSynth + SC-55.SF2 verified identical to GZDoom."
position: 3072
---
Option 2: Rewrite custom renderer to implement full SF2 spec.

Pros:
- Smaller binary (no libfluidsynth dependency)
- Full control over rendering pipeline
- No NDK compatibility concerns
- Can optimize specifically for DOOM's MUS format

Cons:
- Significant work — need to parse all SF2 generators and modulators
- Risk of missing edge cases FluidSynth handles correctly
- Need to implement: envelope generators, filter tracking, key/velocity tracking, modulator routing
- May never match FluidSynth's quality without extensive testing against ground truth

Investigation needed: What SF2 generators/modulators does SC-55.SF2 actually use? Can we implement a minimal subset that covers DOOM's needs? How much work is parsing the full SF2 spec vs our current simplified approach?