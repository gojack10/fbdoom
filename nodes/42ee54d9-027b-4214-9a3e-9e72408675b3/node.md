---
id: "42ee54d9-027b-4214-9a3e-9e72408675b3"
name: "Switch to fluid_synth_process directly"
micro_summary: "fluid_synth_process also returns 0 — confirms bug is in DSP layer, not wrapper"
status: "discarded"
see_also: []
scope: "Bypass fluid_synth_write_float wrapper and call fluid_synth_process directly. Does the DSP work without the wrapper?"
discard_reason: "Returns 0 samples. Confirms bug is in DSP rendering layer (fluid_rvoice_dsp.cpp), not the write_float wrapper. Both use same internal DSP path."
position: 2048
---
## Attempt

Replaced `fluid_synth_write_float()` with `fluid_synth_process(synth, buf_size, 0, NULL, 2, out_bufs)` to bypass the write_float wrapper and call the DSP directly.

## Result

Also returns 0 samples every call. Same behavior as write_float.

## Why it failed

Confirms the bug is in the DSP rendering layer (`fluid_rvoice_dsp.cpp`), not in the write_float wrapper. Both functions use the same internal DSP path. The C++17/NDK incompatibility affects the core rendering, not just one API function.