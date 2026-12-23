---
id: "9f9ca038-1b4c-4f2d-b9e0-8ff31efb645f"
name: "Kill mediaserver → PCM permanently bricked"
micro_summary: "Restarted mediaserver to reset audio HAL state. PCM device became permanently inaccessible — mPcm=0x0 persists across all subsequent audio attempts until full reboot. Tinyalsa pcm_open() fails at HW_PARAMS ioctl (ENOTTY). Device file opens fine."
status: "discarded"
see_also: []
discard_reason: "Killing mediaserver permanently bricked PCM device — mPcm=0x0 persists across all subsequent audio attempts until full reboot. Tinyalsa pcm_open() fails at HW_PARAMS ioctl (ENOTTY)."
position: 1024
---
Restarted mediaserver to reset audio HAL state. PCM device became permanently inaccessible — mPcm=0x0 persists across all subsequent audio attempts until full reboot. Tinyalsa pcm_open() fails at HW_PARAMS ioctl (ENOTTY). Device file opens fine.