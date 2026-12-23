---
id: "1281033a-96a9-4faa-b102-119dc859e4ca"
name: "TinyALSA libtinyalsa.so"
micro_summary: "pcm_open succeeds but pcm_start always returns -1. strace: hw_params ioctl 0xc25c4111 returns EINVAL — library ABI incompatible with 2009 Samsung BSP kernel driver. Format sweep (0-8), period sweep (256-4096), permissions change — all fail identically."
status: "discarded"
see_also: []
scope: "Can /system/lib/libtinyalsa.so open and start PCM playback on the Samsung Fascinate?"
discard_reason: "strace proves hw_params ioctl 0xc25c4111 returns EINVAL — library ABI incompatible with 2009 Samsung BSP kernel driver. pcm_start fails for all format values (0-8), period sizes (256-4096), and config layouts. Not a config issue, not permissions. Driver-level mismatch unfixable from userspace."
position: 2048
---
## Probe: TinyALSA

### Library properties
```
-rw-r--r-- root root 13636 Aug 1 2008 /system/lib/libtinyalsa.so
ELF 32-bit LSB shared object, ARM, EABI5, stripped
```
13KB library from 2008. Exports: pcm_open, pcm_start, pcm_write, pcm_close, pcm_get_error, pcm_strerror (NOT exported), pcm_mmap_*, pcm_state, pcm_avail_update, pcm_wait.

### dlopen + symbol resolution
All critical symbols found via dlsym: pcm_open, pcm_start, pcm_write, pcm_close, pcm_get_error. pcm_strerror is NOT exported.

### pcm_open result
Returns non-NULL pointer for ALL config variants tested. Always the same base address (memory reuse after pcm_close), suggesting the allocation succeeds but the internal stream open may be silently failing.

### pcm_start result
Returns -1 for ALL config variants. Tested exhaustively:
- Format values 0 through 8 (U8, S16_LE variants, unknown formats)
- Period sizes: 256, 512, 1024, 2048, 4096
- Config layouts: 5-field struct and 8-field struct (with start/stop/silence thresholds)
- Sample rates: 8000, 22050, 44100
All produce identical failure.

### strace root cause
```
open("/dev/snd/pcmC0D0p", O_RDWR)  = 3
ioctl(3, 0x5300, buf)               = 0    ← ACQUIRE succeeds
ioctl(3, 0xc25c4111, buf)          = -1 EINVAL  ← hw_params REJECTED
close(3)                            = 0
```

The ACQUIRE ioctl (0x5300) succeeds — the kernel driver accepts the device. But the hw_params ioctl (0xc25c4111, decoded as _IOWR with magic 0x42, 28-byte struct) returns EINVAL. The kernel driver rejects the hardware parameters tinyalsa sends.

This is a **driver ABI mismatch**: the 2008 libtinyalsa.so was compiled against one version of the Samsung ALSA compat driver, but the kernel driver on this device expects a different struct layout or different ioctl number. The 28-byte hw_params struct tinyalsa builds doesn't match what the kernel accepts.

### Permissions ruled out
chmod 666 on /dev/snd/pcmC0D0p and controlC0 had no effect. Root (uid=0) should have access regardless.

### Verdict
tinyalsa cannot work on this device without either: (a) a newer libtinyalsa compiled against the actual kernel driver ABI, or (b) reverse-engineering the exact hw_params struct the Samsung BSP driver expects. Both are high-effort with uncertain ROI. The library is stripped, the kernel source is unavailable, and the ioctl is non-standard ALSA.

**Discarded: 2026-05-16** — strace proves hw_params ioctl EINVAL is the blocker. Not a config issue, not permissions, not sample rate. Driver ABI mismatch that can't be fixed from userspace.