---
id: "9d5f2134-0320-46b6-b6ba-ab8db7fc68fb"
name: "SIGPIPE Crash"
micro_summary: "SIGPIPE from stderr capture pipe crashing Doom. Fixed by disabling pipe redirect, keeping I_TermLog bridge."
status: "in_progress"
see_also: []
scope: "Post-init crash traced to SIGPIPE from broken stderr capture pipe. ndk-stack revealed crash at I_SetPalette:printf. Fixed by disabling pipe redirect."
warnings: "signal() symbol not available on Gingerbread bionic libc — binary fails to link. Must use sigaction() instead."
position: 4096
---
Terminal output via `printf()` goes to stdout (fd 1). The discarded [stderr capture pipe via dup2](../0e9db72a-31b0-4a28-8bdc-327507b05ab8/node.md) approach redirected stdout/stderr to a pipe — but when the pipe's read end closed during init, the next `printf()` sent SIGPIPE, crashing the process.

Fix: disabled the pipe redirect entirely. `I_TermLog()` callback bridge still captures game events without touching stdout/stderr. Terminal panel works, no pipe, no crash.

WHY: SIGPIPE from a closed pipe is unrecoverable — the signal kills the process unless caught. Better to not redirect stdout at all and use the explicit callback bridge.