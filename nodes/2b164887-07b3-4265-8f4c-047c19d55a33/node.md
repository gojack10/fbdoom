---
id: "2b164887-07b3-4265-8f4c-047c19d55a33"
name: "Audioflinger state corruption"
micro_summary: "Repeated crashes (SEGV in libstagefright destructors) corrupt audioflinger state — even working test binaries go silent until phone reboot."
status: "discarded"
see_also: []
scope: "Why did test_audiowrapper go silent mid-session despite returning success from all API calls?"
discard_reason: "Audioflinger corruption is a side effect of crashes, not a path to fixing doom's audio. Reboot clears it. Noted as a warning on Doom Playback."
position: 2048
---
After repeated process crashes (SEGV in libstagefright_foundation.so destructors on exit), the audioflinger service enters a state where new AudioTrack writes succeed (positive byte returns) but produce no audible output.

Affected all processes — even freshly-launched test_audiowrapper was silent. Only a full phone reboot clears the corruption.

The crash on exit: AudioTrack objects allocated via NDK libstdc++ new() can't be safely deleted (allocator mismatch with bionic heap). When the process exits, __cxa_finalize runs libstagefright_foundation.so destructors that crash trying to destroy stale Vector objects.

Practical rule: after repeated audio test crashes, reboot the phone before trusting silence results.