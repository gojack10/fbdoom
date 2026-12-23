---
id: "3d9cfaec-ba3a-4a1d-8feb-c5e05d407918"
name: "Probe A: MUS→MIDI event stream dump"
micro_summary: "Dump first 200 MIDI events from MUS→MIDI conversion + full event counts. What does the input to the renderer actually look like?"
status: "in_progress"
see_also: []
scope: "Dump first 200 MIDI events from MUS→MIDI conversion + full event counts. What does the input to the renderer actually look like?"
position: 17408
---
Dumped first 200 MIDI events + full counts over 10853 total. Five revelations:

**1. Zero explicit NOTEOFF.** 4072 NOTEON, 0 NOTEOFF. DOOM MUS has literally zero note-off events. Everything is implicit — new notes replace old ones per channel, plus CC7 shapes note termination.

**2. CC7 IS the envelope.** Ch0 ticks 1-278: CC7 sweeps from 86→126 (attack) then back down to 0 (release) in ~30-tick steps. That's a full ADSR envelope done via CC7 volume automation, not MIDI ADSR generators. DOOM doesn't use ADSR at all — CC7 is attack-decay-sustain-release.

**3. PGM events scrambled at tick 0.** MUS header says ch0=6, ch1=37, ch2=48, ch3=51, ch4=81. MIDI PGM events assign: ch0→48, ch1→51, ch2→37, ch3→81, ch4→6. Same set of instruments but on wrong channels. The MUS score's program changes use a different channel ordering than the header.

**4. Ch9 gets PGM=0 at tick 370.** Program 0 in SC-55.SF2 maps to sample 372 (orig_key=109, 7-sample loop). That's a tiny percussive noise sample stretched to note 75 — the high-pitched warble source.

**5. Ch9 vel=0 events.** NOTEON with vel=0 at regular intervals (ticks 383, 414, 447, 474...). These are DOOM's implicit note-offs. Parser bug: m[pos-2] checks the channel byte (0x90 status), not velocity byte. vel=0 events NOT converted to type 0x80, so renderer ignores them.