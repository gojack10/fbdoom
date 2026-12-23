---
id: "5ea7fa05-45c6-4b29-abde-b66f3c89e95a"
name: "Test Binary"
micro_summary: "Does a standalone C binary playing PCM through libaudiowrapper.so produce audible sound?"
status: "resolved"
see_also: []
scope: "Does a standalone C binary playing PCM through libaudiowrapper.so produce audible sound?"
position: 2048
---
Standalone test binary (test_audiowrapper) proves the full chain: dlopen libaudiowrapper.so → audio_init(44100, 16) → audio_write PCM → audible 440Hz tone confirmed by user. initCheck returns 0, write returns full byte count (88200). Baseline for doom integration.