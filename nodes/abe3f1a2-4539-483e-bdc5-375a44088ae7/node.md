---
id: "abe3f1a2-4539-483e-bdc5-375a44088ae7"
name: "MUSIC Stream Type"
micro_summary: "Try AUDIO_STREAM_MUSIC (type 3) instead of DEFAULT or ALARM as volume workaround"
status: "discarded"
see_also: []
scope: "Try AUDIO_STREAM_MUSIC (type 3) instead of DEFAULT or ALARM as volume workaround"
discard_reason: "MUSIC stream produces silence — routing issues even with NORMAL ringer mode"
position: 3072
---
Tried AUDIO_STREAM_MUSIC (type 3). Initial attempt produced silence because ringer mode was SILENT, which mutes MUSIC stream (affected streams mask 0x2e includes MUSIC). After reboot ringer mode was NORMAL, but MUSIC stream still produced no audible output — likely routing the signal through a different codec path that doesn't reach the speaker.