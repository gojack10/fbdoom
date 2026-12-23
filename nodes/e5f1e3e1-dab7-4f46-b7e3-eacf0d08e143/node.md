---
id: "e5f1e3e1-dab7-4f46-b7e3-eacf0d08e143"
name: "Init SIGPIPE"
micro_summary: "Why did doom crash on startup after adding the sound backend?"
status: "discarded"
see_also: []
scope: "Why did doom crash on startup after adding the sound backend?"
discard_reason: "Fixed: removed fprintf(stderr) from I_InitSound. Doom runs headless on framebuffer with no connected terminal — stderr write goes to broken pipe → SIGPIPE."
position: 1024
---
I_InitSound called fprintf(stderr, ...) which sent SIGPIPE and crashed doom. Root cause: doom runs headless on framebuffer with no connected terminal — stderr write goes to broken pipe. Fix: remove all fprintf/printf from Android backend init functions. Use debug log file (/data/local/tmp/snd.log) instead.