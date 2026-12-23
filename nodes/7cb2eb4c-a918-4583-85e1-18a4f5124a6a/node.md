---
id: "7cb2eb4c-a918-4583-85e1-18a4f5124a6a"
name: "Backend Compiled"
micro_summary: "Does i_android_sound.c compile, deploy, and initialize without crashing?"
status: "in_progress"
see_also: []
scope: "Does i_android_sound.c compile, deploy, and initialize without crashing?"
position: 1024
---
i_android_sound.c builds and links for Android. Doom deploys and runs on device. Audio init: dlopen libaudiowrapper.so OK, dlsym all symbols OK, audio_init returns 0. Mixer writes return positive byte counts per batch. However, audioflinger output thread stays in standby with PCM handle NULL — see [Why does audio not work?](../9baee93a-85c3-4f4b-aaaa-0c7f1db37fdc/node.md).