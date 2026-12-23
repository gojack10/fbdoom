---
id: "bf54555b-af5c-42c9-9649-b633e21e39ee"
name: "Sounds Load"
micro_summary: "Does doom find and load sound data from the WAD, and does the mixer produce output?"
status: "in_progress"
see_also: []
scope: "Does doom find and load sound data from the WAD, and does the mixer produce output?"
position: 3072
---
I_StartSound called, I_GetSfxLumpNum finds WAD lumps, load_sound_data returns PCM pointers, channels arm with data. Mixer thread processes channels and writes to AudioTrack (positive byte returns). Confirmed via debug log. However, audioflinger does not output the mixed audio — see [Why does audio not work?](../9baee93a-85c3-4f4b-aaaa-0c7f1db37fdc/node.md).