---
id: "c4ba1293-0570-4d88-8921-2fee01a43049"
name: "AudioFlinger Native"
micro_summary: "AudioFlinger binder service confirmed alive. Audio works via C++ AudioTrack with DEFAULT stream, 4096-byte buffer (~46ms latency), speaker routing. All audio issues resolved — see [[Why does audio not work?|9baee93a-85c3-4f4b-aaaa-0c7f1db37fdc]] for root-cause analysis."
status: "in_progress"
see_also: []
scope: "Can we create a native audio Track through AudioFlinger from C code to play PCM samples? Push-model write() confirmed: AudioTrack.write() returns positive byte counts. Audio now works — see [[Why does audio not work?|9baee93a-85c3-4f4b-aaaa-0c7f1db37fdc]] for resolved root-cause analysis."
position: 4096
---
## AudioFlinger Native API

AudioFlinger is the Android audio framework service. Push-model write() returns positive bytes. Audio works through speaker at ~46ms latency.

### Working path

C++ AudioTrack via libmedia.so (read the child of that name) with DEFAULT stream, 4096-byte buffer. Placement new bypasses bionic malloc corruption (see [Bionic malloc corruption](../5a22ebd9-1972-49fa-9f3a-14fc8960fc62/node.md)). DEFAULT stream routing forced to SPK (back speaker) via ALSA mixer override — see [Volume Ceiling](../d8fbd60d-ce8b-4a69-88ca-1f0ed2984d90/node.md).

### Music integration

Software MIDI synth feeds PCM into the same AudioTrack via the mixer thread. Read the Music Backend child node.

### Crash terrain

The preloading sequence required for libaudiowrapper.so to load without crashing is mapped in [Crash Probe Map](../8c399c6d-533e-4411-b174-893a1d92df1e/node.md) (10 discarded configurations, 4 warnings).