---
id: "25ea6484-212d-45d8-8a54-8968f19e0255"
name: "Constructor signature"
micro_summary: "What is the exact AudioTrack constructor signature in libmedia.so, and does our C++ declaration produce the matching mangled name?"
status: "in_progress"
see_also: []
scope: "What is the exact AudioTrack constructor signature in libmedia.so, and does our C++ declaration produce the matching mangled name?"
position: 3072
---
Three iterations to match the mangled name:

Attempt 1: set() after default ctor — produced _ZN7android10AudioTrack3setEijijiPFviPvES1_ii. libmedia.so has set() with sp<IMemory> param: _ZN7android10AudioTrack3setE19audio_stream_type_tj14audio_format_tji20audio_output_flags_tPFviPvS4_ES4_iRKNS_2spINS_7IMemoryEEEbi. No match.

Attempt 2: Plain-int constructor AudioTrack(int,int,int,int,int,int,callback,user,int,int) — produced _ZN7android10AudioTrackC1EiiiiiiPFviPvES1_ii. libmedia.so has C1EijiiijPFviPvS1_ES1_ii. Mismatch: sampleRate is uint (j), flags is uint (j), callback has 3 params not 2.

Attempt 3 (working): AudioTrack(int streamType, unsigned int sampleRate, int format, int channelCount, int bufferSize, unsigned int flags, void(*)(int,void*,void*) callback, void* user, int minBuffer, int notificationInterval) — produced _ZN7android10AudioTrackC1EijiiijPFviPvS1_ES1_ii. Exact match.

Mangling key: i=int, j=unsigned int, PFviPvS1_=void(*)(int,void*,void*), S1_=void*.