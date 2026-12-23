---
id: "0eabae57-f94a-4970-abb7-0a364f51487c"
name: "Java AudioTrack via dalvikvm"
micro_summary: "Hub for Java AudioTrack probes on this CM 4.2.2 ROM. All paths blocked — Dalvik VM can't start separately from Zygote. Four decomposed probes documented in children."
status: "discarded"
see_also: []
scope: "Hub for Java AudioTrack probes on this CM 4.2.2 ROM. All paths blocked — Dalvik VM can't start separately from Zygote. Children document the decomposed probes."
discard_reason: "Java AudioTrack via dalvikvm is not viable on this CM 4.2.2 ROM. Dalvik VM crashes during init (dvmAbort at dvmFindSystemClass during dvmGcStartupClasses). New VM instances can't start separately from Zygote. See children for decomposed probe details."
position: 1024
---
