---
id: "d8935ef8-02b4-4791-a4cb-68817b65dedf"
name: "CC7 is the envelope, not ADSR"
micro_summary: "DOOM MUS uses CC7 channel volume for all note shaping — attack, decay, sustain, release. Notes never turn off explicitly; CC7 sweeps create the full ADSR curve. Our renderer applied both ADSR envelopes AND CC7 volume, creating double-envelope fighting."
status: "in_progress"
see_also: []
scope: "DOOM MUS uses CC7 channel volume for all note shaping — attack, decay, sustain, release. Notes never turn off explicitly; CC7 sweeps create the full ADSR curve. Our renderer applied both ADSR envelopes AND CC7 volume, creating double-envelope fighting."
position: 1024
---
DOOM MUS uses CC7 (channel volume, MIDI controller 7) for ALL note shaping. Notes never turn off explicitly — CC7 sweeps from 0→127 (attack) then back down to 0 (release) in ~30-tick steps, creating a full ADSR curve via volume automation.

Our renderer applied hardcoded ADSR envelopes AND CC7 volume multiplier, creating double-envelope fighting where ADSR release killed notes before CC7 finished its sweep. Fix: disable ADSR (eg=1.0 always, es=0), let CC7 do all shaping.

Verified by H1/H3: removing ADSR made audio dramatically closer to DOOM E1M2 — bass became correct, structure audible. The CC7-as-envelope discovery is the single most impactful finding of this session.