---
id: "00ad6719-2720-4724-9b74-39365a404847"
name: "Bootclasspath analysis"
micro_summary: "Does the bootclasspath contain valid system classes? Why does the Dalvik VM abort during dvmGcStartupClasses despite valid-looking jars?"
status: "discarded"
see_also: []
scope: "Does the bootclasspath contain valid system classes? Why does the Dalvik VM abort during dvmGcStartupClasses despite valid-looking jars?"
discard_reason: "Bootclasspath jars contain valid classes.dex (version 035) and match Zygote's BOOTCLASSPATH exactly — VM still crashes. Root cause is a VM initialization bug, not missing classes."
position: 2048
---
Pulled core.jar (1.3MB) and framework.jar (4.0MB) from device. Both contain classes.dex (Dalvik executable, version 035) — standard format, valid header. No .odex files exist on this ROM.

BOOTCLASSPATH from Zygote environ (cat /proc/2200/environ):
/system/framework/core.jar:/system/framework/core-junit.jar:/system/framework/bouncycastle.jar:/system/framework/ext.jar:/system/framework/framework.jar:/system/framework/telephony-common.jar:/system/framework/mms-common.jar:/system/framework/android.policy.jar:/system/framework/services.jar:/system/framework/apache-xml.jar

Tried dalvikvm and app_process with exact Zygote bootclasspath — identical crash. The jars are valid but the Dalvik VM on this ROM can't start a new instance regardless of bootclasspath. Root cause is not a missing jar but a VM initialization bug or limitation in this CM 4.2.2 build.