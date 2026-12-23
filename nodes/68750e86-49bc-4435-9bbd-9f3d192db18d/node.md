---
id: "68750e86-49bc-4435-9bbd-9f3d192db18d"
name: "Soft-clip hard-clamp missing"
micro_summary: "render_e1m2 lacked int16 clamp after soft-clip. Production code has it. Fixed, still distorted."
status: "discarded"
see_also: []
scope: "render_e1m2.c soft-clip lacked int16 hard-clamp after compression curve. Production code (i_android_sound.c:208) clamps to ±32767 after soft-clip. Test tool cast int32→int16 directly, allowing wrap-around distortion on loud passages."
discard_reason: "Hard-clamp fix correct but E1M2 still distorted. Not the root cause."
position: 1024
---
render_e1m2.c soft-clip: ax = ax/(1+ax/32767*.5f) can produce values >32767 which wrap when cast to int16_t. Production code adds: if(s>32767) s=32767. Fixed by adding hard-clamp. Still distorted after fix — not the root cause.