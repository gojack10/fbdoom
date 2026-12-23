---
id: "55eeafa2-fa6f-4136-a7ea-e18d20de13ce"
name: "Rust + NDK armv7-linux-androideabi exploration"
micro_summary: "Initial path attempted: set up Rust cross-compile via rustup target `armv7-linux-androideabi` + Android NDK linker, write a Rust port (doom-rs or similar) with a new platform backend for fb0+evdev+ALSA. Abandoned wholesale before any code was written because fbdoom in C already does the entire substrate dance for headless framebuffer+evdev devices (Raspberry Pi lineage). The Rust toolchain remains installed on the Mac but is unused by this project."
status: "discarded"
see_also: []
scope: "Initial path attempted: set up Rust cross-compile via rustup target `armv7-linux-androideabi` + Android NDK linker, write a Rust port (doom-rs or similar) with a new platform backend for fb0+evdev+ALSA. Abandoned wholesale before any code was written because fbdoom in C already does the entire substrate dance for headless framebuffer+evdev devices (Raspberry Pi lineage). The Rust toolchain remains installed on the Mac but is unused by this project."
discard_reason: "fbdoom in C already implements the full headless-framebuffer substrate dance (fb0 + evdev + ALSA) — same target as a Rust port. Writing a new Rust backend would duplicate that work without adding capability. The Rust toolchain (rustup target armv7-linux-androideabi + Android NDK linker) remains installed on the Mac but unused."
position: 5120
---
