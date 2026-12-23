---
id: "92d61995-e49f-47e0-8fb6-30a841b88027"
name: "OP41 direct note assignment"
micro_summary: "OP41 zone mapping verified correct (test_mapping + test_scale). E1M2 render distortion traced to custom renderer — FluidSynth proves MUS→MIDI conversion + SC-55.SF2 combo is correct. Next: decide FluidSynth integration vs renderer rewrite."
status: "in_progress"
see_also: []
scope: "SC-55 uses op=41 (keyRange generator) as per-zone direct MIDI note number, NOT a key range. Each zone alternates SAMPLE_ID(op=48) + OP41(note_number). The old nearest-orig_key zone builder assigned wrong samples to almost every note. Fix applied to sf2_loader.c zone builder — mapping verified correct by test_mapping and test_scale. E1M2 still fails for a different reason."
position: 1024
---
## 2026-05-19 — Root cause discovered: OP41 note mapping

**The discovery:** SC-55's pgen chunk uses op=41 (standard SF2 keyRange op code) as a per-zone direct MIDI note number. Each zone has exactly two generators: SAMPLE_ID(op=48) + OP41(note). The OP41 value IS the MIDI note number to assign the sample to.

**How the old code broke it:** The old zone builder collected all SAMPLE_ID references from all zones, then used nearest-orig_key to assign them across the 128-note keyboard. For programs with OP41-defined mappings, this assigned the wrong sample to almost every note.

**Example — prog 63 (Synth Brass 2):**
| Notes | Old (nearest-orig_key) | Correct (OP41) |
|-------|----------------------|----------------|
| 0-72  | sample 283 (key=92)  | varied per OP41 |
| 71    | sample 283           | sample 283      |
| 72    | sample 283           | sample 275      |
| 73    | sample 283           | sample 324      |
| ...   | sample 283           | ...             |
| 83    | sample 283           | sample 301 (key=65) |
| 84    | sample 283           | sample 326 (key=65) |

**Fix:** Rewrote the zone builder in sf2_loader.c to:
1. Walk each preset's pgen records, tracking the current SAMPLE_ID
2. When OP41 is encountered, map its value as direct MIDI note number for the tracked sample
3. Unmapped notes fill by nearest mapped note (fallback for partial-keyboard instruments)
4. Consecutive notes with same sample compress into key-range zones

**Implementation detail:** The OP41 op code is 41 (0x29) — standard SF2 keyRange. But SC-55 uses it with single-note values [val], not packed (lo<<8)|hi. The old "packed encoding correction" that was reverted in a prior session was right to be reverted.

**Pending:** Fix is applied but audio not yet confirmed. Run render_e1m2, play /tmp/e1m2_rendered.wav, verify E1M2 sounds correct.

---

### 2026-05-19 20:32 UTC

### 2026-05-19 — Verification session: mapping correct, E1M2 still broken

test_mapping confirms OP41 zone mapping is correct per-instrument. test_scale confirms rendering pipeline works (7 instruments beautiful). But render_e1m2 still produces distorted audio that goes silent after a few seconds. Five bugs found and fixed, none sufficient — problem has another layer.