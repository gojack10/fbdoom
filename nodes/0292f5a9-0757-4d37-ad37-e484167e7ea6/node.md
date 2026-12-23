---
id: "0292f5a9-0757-4d37-ad37-e484167e7ea6"
name: "Plain-int constructor"
micro_summary: "Can we use the simpler C1(int,int,int,int,int,int,...) constructor with all plain int params?"
status: "discarded"
see_also: []
scope: "Can we use the simpler C1(int,int,int,int,int,int,...) constructor with all plain int params?"
discard_reason: "All-int constructor produced mangled name _ZN7android10AudioTrackC1EiiiiiiPFviPvES1_ii — libmedia.so has _ZN7android10AudioTrackC1EijiiijPFviPvS1_ES1_ii. Two mismatches: sampleRate is unsigned int (j not i), flags is unsigned int, and callback takes 3 params not 2. Required iterative symbol matching to resolve."
position: 1024
---
