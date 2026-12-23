---
id: "8f06dce5-39cc-474e-81c1-4553e4b01be1"
name: "Polyphonic per channel + voice stealing"
micro_summary: "Allow notes to stack per channel (FluidSynth-style polyphony), vel=0 kills specific note+channel combo, CC7 fades old notes smoothly. Voice stealing as safety net when MAX_N hit."
status: "discarded"
see_also: []
scope: "Allow notes to stack per channel (FluidSynth-style polyphony), vel=0 kills specific note+channel combo, CC7 fades old notes smoothly. Voice stealing as safety net when MAX_N hit."
discard_reason: "Superseded by FluidSynth ground truth — if FluidSynth sounds perfect with same MIDI events, no amount of custom renderer tweaking will match it."
position: 19456
---
Allowed polyphonic stacking per channel — no forced monophonic replacement. vel=0 kills specific note+channel combo (not all notes on channel). CC7 handles envelope shaping for smooth crossfades. Voice stealing as safety net: when MAX_N hit, kill quietest note (lowest CC7 volume).

Result: Rendered without hitting MAX_N (voice stealing worked). Not tested by user — session ended before listen. Superseded by FluidSynth ground truth which proved the entire custom renderer is the problem, making further renderer tweaks moot.

Why discarded: H5 was the most sophisticated custom renderer attempt but was superseded by the FluidSynth ground truth probe. If FluidSynth + SC-55.SF2 sounds perfect with the same MIDI events, then no amount of custom renderer tweaking will match it. Next session decides between FluidSynth integration vs custom renderer rewrite.