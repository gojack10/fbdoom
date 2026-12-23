---
id: "b3032ee8-2ef9-431e-83d1-4f234ad3cd17"
name: "Sample rate ratio fix"
micro_summary: "32000→44100 rate ratio missing from pitch calc. Fixed but corruption persists."
status: "discarded"
see_also: []
scope: "SC-55 samples at 32000 Hz, output at 44100 Hz. Missing ratio caused ~4.3 semitone pitch error. Fix: sample_inc *= sample_rate / output_rate. Correct fix but did not resolve E1M2 corruption."
discard_reason: "Rate ratio fix is correct (sample_inc = powf(2, semitones/12) * sample_rate/output_rate) but did not resolve the corruption. Single notes at correct pitch still sound wrong through the pipeline."
position: 9216
---
