---
id: "05347e6e-e4ff-4070-aabb-c6067cd03141"
name: "Try fluid_synth_write_float"
micro_summary: "fluid_synth_write_float returns 0 samples; segfault with setnum, silent zero with setint"
status: "discarded"
see_also: []
scope: "Test fluid_synth_write_float as the render path. Does it produce audio on Android?"
discard_reason: "Returns 0 samples despite active voices. Segfault with setnum, silent zero with setint for sample-rate. Bug is in DSP layer, not wrapper."
position: 1024
---
## Attempt

Used `fluid_synth_write_float(synth, buf_size, music_buf_l, 0, 1, music_buf_r, 0, 1)` to render FluidSynth audio into float buffers.

## Result

Returns 0 samples every call despite 15 active voices. Also caused segfault when `fluid_settings_setnum` was used for sample-rate (reverted to `fluid_settings_setint` to fix crash, but still returns 0).

## Why it failed

The write_float wrapper calls fluid_synth_process internally. If the DSP layer fails, both return 0. This probe confirmed the bug exists but didn't isolate whether it's in the wrapper or the DSP.