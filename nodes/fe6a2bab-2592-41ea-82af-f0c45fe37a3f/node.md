---
id: "fe6a2bab-2592-41ea-82af-f0c45fe37a3f"
name: "Buffer drain calculation"
micro_summary: "Quantified drain mechanics: 512 samples @ 44100 Hz = 11.61ms audio. Sleep 12000µs. Processing ~0.02ms. Total cycle 12.02ms. Net drain = 12.02 - 11.61 = 0.41ms/cycle. AudioTrack buffer 65536 bytes = 32768 samples = 743ms. Cycles to drain: 743/0.41 = ~1800 = ~21 seconds. After drain, AudioFlinger standby timeout (3000ms) fires → PCM enters standby."
status: "resolved"
see_also: []
scope: "Quantified drain mechanics: 512 samples @ 44100 Hz = 11.61ms audio. Sleep 12000µs. Processing ~0.02ms. Total cycle 12.02ms. Net drain = 12.02 - 11.61 = 0.41ms/cycle. AudioTrack buffer 65536 bytes = 32768 samples = 743ms. Cycles to drain: 743/0.41 = ~1800 = ~21 seconds. After drain, AudioFlinger standby timeout (3000ms) fires → PCM enters standby."
position: 1024
---
## 2026-05-17 — Drain mechanics

Each mixer cycle:
- Audio produced: 512 samples @ 44100 Hz = 11.61ms
- Sleep: 12000µs
- Processing: ~0.02ms
- Total wall-clock: 12.02ms
- Net drain per cycle: 12.02 - 11.61 = 0.41ms

AudioTrack buffer: 65536 bytes = 32768 mono samples = 743ms at 44100 Hz
Cycles to empty: 743 / 0.41 = ~1800 cycles
Time to empty: 1800 × 12.02ms = ~21.6 seconds

After buffer empties: AudioFlinger output thread has no data → standby timeout (3000ms) fires → PCM enters standby → mPcm=0x0, standby=1.

With fix (11610µs sleep): cycle produces 11.61ms audio in 11.63ms wall-clock = 99.97% of real-time. Buffer stays nearly full indefinitely.