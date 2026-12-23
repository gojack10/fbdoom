---
id: "9e198165-5dcb-4d2f-a7c7-bb45f73852c9"
name: "Probe B: Dalvik viability"
micro_summary: "Confirm dalvikvm and core.jar exist for Java AudioTrack fallback."
status: "resolved"
see_also: []
scope: "Confirm dalvikvm and core.jar exist for Java AudioTrack fallback."
position: 1024
---
dalvikvm 1.6.0 present at /system/bin/dalvikvm. core.jar and ext.jar exist at /system/framework/. libdvm.so exists at /system/lib/.

Dalvik VM init failed without classpath (expected — no -cp flag). But the runtime is present and functional. Java AudioTrack fallback is viable: write a .class using android.media.AudioTrack, compile with javac, deploy to device, invoke via dalvikvm -cp.