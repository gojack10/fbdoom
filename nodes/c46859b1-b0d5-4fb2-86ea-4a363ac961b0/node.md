---
id: "c46859b1-b0d5-4fb2-86ea-4a363ac961b0"
name: "Reference WAVs (system fluidsynth)"
micro_summary: "Ground truth WAVs via system fluidsynth CLI — proves mus2midi.cpp + SC-55.SF2 combo is correct"
status: "in_progress"
see_also: []
scope: "E1M1, D_INTRO, D_E1M2 rendered flawlessly at 44100 Hz / poly=128 with SC-55.SF2 via system fluidsynth CLI. Proves mus2midi.cpp + SC-55.SF2 combo is correct. Reference WAVs in ~/Downloads/."
position: 5120
---
## 2026-05-22 — ground truth via system fluidsynth CLI

Rendered E1M1, D_INTRO, and D_E1M2 using system fluidsynth 2.5.4 CLI at 44100 Hz / poly=128 with SC-55.SF2:

- `fluidsynth -a null --gain=1.0 -g 0.5 -F output.wav -f 16 -r 44100 SC-55.SF2 song.mid`
- All three WAVs sound flawless — correct instruments, correct percussion, correct timing
- Proves mus2midi.cpp + SC-55.SF2 combo is correct
- The bugs were in our custom event-processing loop (pre_render_song), not in MUS→MIDI conversion

Reference WAVs in ~/Downloads/ for comparison with on-device renders.