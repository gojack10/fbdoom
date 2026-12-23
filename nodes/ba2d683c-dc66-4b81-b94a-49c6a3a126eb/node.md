---
id: "ba2d683c-dc66-4b81-b94a-49c6a3a126eb"
name: "Build target"
micro_summary: "Cross-compile target facts: device is API 17 but builds against NDK API 21 work fine in practice (do not chase r10/r11). ARMv7 char defaults unsigned — this is the source of the signed-char ticcmd bug."
status: "resolved"
see_also: []
scope: "Cross-compile target facts: device is API 17 but builds against NDK API 21 work fine in practice (do not chase r10/r11). ARMv7 char defaults unsigned — this is the source of the signed-char ticcmd bug."
warnings: "ARM `char` defaults to UNSIGNED. `ticcmd_t.forwardmove` and `sidemove` MUST be declared `signed char` in d_ticcmd.h. Plain `char` wraps negative movement (-50) to huge positives (206), which means pushing back propels the player forward at mach speed. The explicit `signed char` in the struct is sufficient — `-fsigned-char` compile flag is redundant and not needed.\nDevice is API 17 but NDK API 21 builds work in practice. Do not chase NDK r10/r11 for \"proper API 17 support\" — bionic ABI is stable enough for the small libc surface that fbdoom uses."
position: 4096
---
- **Device**: Samsung Fascinate, Android 4.2.2, ARMv7, API level 17
- **CPU**: ARMv7-A (32-bit), single-core 1GHz Hummingbird (S5PC110)
- **NDK target used**: `armv7a-linux-androideabi21` (API 21). Works in practice on the API 17 device despite the version mismatch — bionic ABI is stable enough for the small surface that fbdoom uses (libc, libm, mmap, ioctl, evdev). Do not waste time chasing NDK r10/r11 just because the device is officially API 17.
- **char signedness**: ARM `char` defaults to **unsigned** under both clang and gcc. This silently broke `ticcmd_t.forwardmove`/`sidemove` until we caught it. Fix: declare those fields as `signed char` in `d_ticcmd.h`. The explicit type in the struct is sufficient — `-fsigned-char` compile flag is redundant and not used in the Makefile.