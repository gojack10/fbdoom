---
id: "f5e67d15-d0ba-4e08-a715-db620f3c706e"
name: "Sample data loading verified"
micro_summary: "Sample 294 plays beautifully. Raw shdr dumps confirm start@20/end@24 correct. Short samples 223/353/373 (19-60ms) are genuinely short in the SF2 — not a loader bug."
status: "resolved"
see_also: []
scope: "Sample loading from SF2 smpl chunk is correct. Raw shdr byte dumps, PCM extraction, and null-padding-after-end verification confirm shdr fields use correct offsets and are sample counts, not byte offsets."
position: 15360
---
## 2026-05-19 — Verdict: Sample data loading correct

Raw PCM extraction verified across 4 samples:

- **Sample 294 (violin)**: "fine dooooo" — proves loader reads correct data at correct offsets.
- **Samples 223/353/373**: "corrupted" sound — but these are genuinely 19-60ms short in the SF2.

Evidence:
- test_smpl_verify.c: raw bytes at computed smpl offset show valid PCM data for all 4 samples
- Bytes after each sample's end marker are all zeros — confirms end boundaries are correct
- smpl chunk is at file offset 200, sample 294 data at offset 4,578,096 — well within 10MB file

The short samples (223: 610 samples/19ms, 353: 1111 samples/34ms, 373: 1920 samples/60ms) are genuine SC-55 content. Some SC-55 samples are very short blips — probably one-shot percussion or very short loop segments.