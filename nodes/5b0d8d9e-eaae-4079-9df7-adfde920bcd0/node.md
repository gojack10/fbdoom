---
id: "5b0d8d9e-eaae-4079-9df7-adfde920bcd0"
name: "Standalone audio works"
micro_summary: "All standalone test binaries produce audio via libaudiowrapper.so — confirms audio system is healthy. Narrows silence to doom's process context. Note: preloading all three libs worked in standalone tests but causes crashes in doom's init sequence — see Crash Probe Map."
status: "in_progress"
see_also: []
scope: "Do standalone test binaries produce audio through libaudiowrapper.so on the Fascinate?"
position: 5120
---
All standalone test binaries produce audible audio through libaudiowrapper.so on the Fascinate. This proved the audio system itself is healthy and narrows the silence to doom's process context specifically.

See the three child nodes for individual test results — each covers one aspect of the standalone audio investigation (process context, state corruption, init crash).