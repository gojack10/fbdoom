---
id: "ab2bd8c9-2698-49df-8820-fa0158acf7ef"
name: "Rate Match"
micro_summary: "Does matching the test binary sample rate (44100 Hz) fix the silence?"
status: "discarded"
see_also: []
scope: "Does matching the test binary sample rate (44100 Hz) fix the silence?"
discard_reason: "Switched OUT_RATE from 22050 to 44100 Hz matching test_audiowrapper. Still silent. Sample rate isn't the blocker."
position: 4096
---
Changed OUT_RATE from 22050 to 44100 Hz to match the proven test_audiowrapper config. Rebuilt, deployed, ran. Mixer writes still return positive bytes, test tone still silent. Sample rate wasn't the blocker.