---
id: "6f139b02-fb81-4dca-8e9b-72082e121712"
name: "Audio"
micro_summary: "Audio output on Samsung Fascinate. All audio issues resolved. Four paths discarded (ALSA, TinyALSA, OpenSL, JNI). Working path: C++ AudioTrack via libmedia.so with DEFAULT stream."
status: "in_progress"
see_also: []
scope: "Audio output on Samsung Fascinate. i_android_sound.c bridges doom's sound API to libaudiowrapper.so via dlopen. All audio issues resolved. Working path: C++ AudioTrack via libmedia.so with DEFAULT stream. Music via software MIDI synth (see [[Music Backend|815cc6c0-ac51-436a-bc5d-f88bd0da00da]])."
position: 7168
---
