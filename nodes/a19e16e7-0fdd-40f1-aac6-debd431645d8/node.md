---
id: "a19e16e7-0fdd-40f1-aac6-debd431645d8"
name: "ALSA Direct ioctl"
micro_summary: "Standard ALSA ioctls all fail ENOTTY (errno 25). Raw write fails EPROTONOSUPPORT (errno 77). Samsung ALSA compat driver is a shim, not a real ALSA PCM device."
status: "discarded"
see_also: []
scope: "Can /dev/snd/pcmC0D0p accept standard ALSA kernel ioctls and raw write() for PCM playback?"
discard_reason: "Samsung ALSA compat driver rejects all standard ALSA ioctls with ENOTTY (errno 25). Raw write() fails EPROTONOSUPPORT (errno 77). The device node is a compat shim, not a real ALSA PCM device — requires userspace library speaking Samsung's custom protocol."
position: 1024
---
## Probe: ALSA Direct ioctl

### Device existence
```
crw-rw---- system audio 116, 16 /dev/snd/pcmC0D0p
```
Device node exists, Samsung SMDKC110 card. Owned by system:audio, root can open.

### Standard ALSA ioctls (all fail with ENOTTY)

Test binary opens /dev/snd/pcmC0D0p then issues standard ALSA ioctls:

```
PVERSION:    rc=-1, errno=25 (ENOTTY — Inappropriate ioctl for device)
RESET:       rc=-1, errno=25
PREPARE:     rc=-1, errno=25
START:       rc=-1, errno=25
```

The Samsung ALSA compat driver does NOT speak standard ALSA kernel protocol. Magic number 0x42 ioctls are all rejected.

### Raw write() (fails with EPROTONOSUPPORT)

```
write(fd, pcm_samples, 44100) → rc=-1, errno=77 (EPROTONOSUPPORT — File descriptor in bad state)
```

Device requires ioctl handshake before writes. Without PVERSION/RESET/PREPARE working, raw write is impossible.

### Verdict
The ALSA device node is a compatibility shim, not a real ALSA PCM device. Standard kernel-space ALSA programming cannot reach the hardware. Requires a userspace library that speaks the Samsung compat driver's custom protocol.

**Discarded: 2026-05-16** — ENOTTY on all standard ioctls, EPROTONOSUPPORT on raw write. No path to make this work without reverse-engineering the Samsung ALSA compat driver ABI.