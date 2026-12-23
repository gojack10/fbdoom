---
id: "daf1852c-8c84-44dc-8123-0812d8ee51cb"
name: "Render loop silence"
micro_summary: "RESOLVED: Android max_abs=0 caused by byte offset bug (shdr start/end are byte offsets, loader did start*2 → malloc failure → NULL data). Fixed in a38c5c7 + a70c063. Mac audio still produced noise — root cause later identified as OP41 note assignment."
status: "in_progress"
see_also: []
scope: "RESOLVED: Android max_abs=0 caused by byte offset bug (shdr start/end are byte offsets, loader did start*2 → malloc failure → NULL data). Fixed in a38c5c7 + a70c063. Mac audio still produced noise — root cause later identified as OP41 note assignment."
position: 4096
---
## 2026-05-18 — Resolved

Android max_abs=0 was caused by shdr byte-offset bug. Three independent bugs found and fixed across sf2_loader.c + i_android_music.c (commits a70c063, a38c5c7).

Mac audio still produced noise after all three fixes. Root cause later identified as OP41 note assignment (see Mac playback noise subtree under SC-55 SoundFont).