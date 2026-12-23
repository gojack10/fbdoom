---
id: "7c5c075f-41dc-4973-a95c-dc66406a7683"
name: "gdb on Mac crash debugging"
micro_summary: "gdb on Mac requires codesigning ceremony and still produces \"fatal error internal to GDB\" on arm64 Mach ports. lldb is native, ships with Command Line Tools, no setup. Use non-interactive lldb instead."
status: "discarded"
see_also: []
scope: "gdb on Mac requires codesigning ceremony and still produces \"fatal error internal to GDB\" on arm64 Mach ports. lldb is native, ships with Command Line Tools, no setup. Use non-interactive lldb instead."
discard_reason: "gdb on Mac requires codesigning ceremony and still produces \"fatal error internal to GDB\" on arm64 Mach ports. lldb is native, ships with Command Line Tools, no setup. Use `cat > cmds <<EOF\\nrun args\\nbt\\nquit\\nEOF` and `lldb -s cmds -- ./doom_mac` for non-interactive crash debugging."
position: 4096
---
