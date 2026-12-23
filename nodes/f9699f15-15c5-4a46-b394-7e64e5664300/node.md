---
id: "f9699f15-15c5-4a46-b394-7e64e5664300"
name: "OpenSL ES stub"
micro_summary: "9KB library (2008) exports slCreateEngine but no player creation, buffer queue, or outputmix. Can create engine but nothing that produces sound."
status: "discarded"
see_also: []
scope: "Can /system/lib/libOpenSLES.so create a player object for PCM audio output?"
discard_reason: "9KB stub library exports slCreateEngine but no player creation, buffer queue, or outputmix. Can create an engine object but nothing that produces sound. Full OpenSL ES API not implemented."
position: 3072
---
## Probe: OpenSL ES

### Library properties
```
-rw-r--r-- root root 9284 Aug 1 2008 /system/lib/libOpenSLES.so
```
9KB library from 2008. Suspiciously small for a full OpenSL ES implementation.

### Symbol analysis (via strings)
Exported symbols found:
- `slCreateEngine` — engine creation (present)
- `_Z14liCreateEngine...` — mangled engine internal
- `slQueryNumSupportedEngineInterfaces`
- `slQuerySupportedEngineInterfaces`
- `SL_IID_OUTPUTMIX` — IID constant (present as string, not function)
- `SL_IID_ENGINECAPABILITIES`
- `SL_IID_ENGINE`

Critical symbols MISSING:
- `slCreatePlayer` or any player creation function
- `Realize` — object realization
- `GetInterface` for player interfaces
- `SL_IID_BUFFERQUEUE` — buffer queue audio source
- `SL_IID_ANDROIDSIMPLEBUFFERQUEUE`

### Verdict
This is a stub library that exports the engine creation API but has no player implementation. You can create an engine object but cannot create anything that produces sound. The full OpenSL ES API requires player creation, buffer queue management, and output mix — none of which exist in this 9KB build.

This is consistent with Android 2.3 era where OpenSL ES was early and device vendors often shipped minimal implementations.

**Discarded: 2026-05-16** — No player creation possible. Library is a stub.