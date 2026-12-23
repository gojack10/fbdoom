---
id: "9d009a8a-de3d-42a2-9004-d173b8d17016"
name: "set() after default ctor"
micro_summary: "Can we use AudioTrack default constructor + set() to avoid the complex parameterized constructor?"
status: "discarded"
see_also: []
scope: "Can we use AudioTrack default constructor + set() to avoid the complex parameterized constructor?"
discard_reason: "set() mangled name requires sp<IMemory> parameter — our simplified declaration (int,uint,int,uint,int,callback,user,int,int) produced _ZN7android10AudioTrack3setEijijiPFviPvES1_ii which doesn't exist in libmedia.so. The real set() has sp<IMemory> making it unusable without full Android framework headers."
position: 2048
---
