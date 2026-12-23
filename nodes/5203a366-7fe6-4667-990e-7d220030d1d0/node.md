---
id: "5203a366-7fe6-4667-990e-7d220030d1d0"
name: "FPS/CPU%/RAM header"
micro_summary: "Header row above the scrolling log. Updates once per second. CPU% computed from getrusage() (user+system, delta vs previous tick) — per-process, single-core. RAM from ru_maxrss. Units quirk: ru_maxrss is BYTES on macOS but KILOBYTES on Linux/Android — uses __APPLE__ conditional to divide correctly."
status: "resolved"
see_also: []
scope: "Header row above the scrolling log. Updates once per second. CPU% computed from getrusage() (user+system, delta vs previous tick) — per-process, single-core. RAM from ru_maxrss. Units quirk: ru_maxrss is BYTES on macOS but KILOBYTES on Linux/Android — uses __APPLE__ conditional to divide correctly."
position: 3072
---
Updates once per second above the scrolling log.

## FPS

Frame counter incremented on each `I_FinishUpdate`, divided by elapsed wall-clock seconds since last refresh.

## CPU%

`getrusage(RUSAGE_SELF, ...)` → sum of `ru_utime` and `ru_stime`. Delta since last tick, divided by wall-clock delta. **Per-process, single-core.** A doom process using ~75% of one core shows as 75% here, even though Activity Monitor / top might show ~9% on an 8-core Mac (system-wide percentage). Not a bug — different metric.

## RAM

`getrusage().ru_maxrss`. Units quirk:
- **macOS**: bytes
- **Linux/Android**: kilobytes

Code uses `__APPLE__` conditional:
```c
#ifdef __APPLE__
  ram_mb = ru_maxrss / 1048576;
#else
  ram_mb = ru_maxrss / 1024;
#endif
```

Without this conditional, Android displays ~95776 MB ("KB treated as bytes") or Mac displays 0 MB ("bytes treated as KB").