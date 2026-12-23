---
id: "c145f15b-1436-41f4-857d-8f3e6a4c488c"
name: "stdout+stderr capture"
micro_summary: "Both stdout (fd 1) AND stderr (fd 2) get dup2'd into the terminal panel's pipe. Doom's existing log calls go through `printf()` (stdout), not `fprintf(stderr, ...)`. Capturing only stderr would miss every line of Doom's init log and most gameplay diagnostics. Initial implementation captured only stderr and produced a near-empty terminal."
status: "resolved"
see_also: []
scope: "Both stdout (fd 1) AND stderr (fd 2) get dup2'd into the terminal panel's pipe. Doom's existing log calls go through `printf()` (stdout), not `fprintf(stderr, ...)`. Capturing only stderr would miss every line of Doom's init log and most gameplay diagnostics. Initial implementation captured only stderr and produced a near-empty terminal."
position: 2048
---
The terminal panel's pipe captures BOTH stdout (fd 1) and stderr (fd 2) via `dup2`. Initial implementation only captured stderr, which produced a near-empty terminal because Doom's existing log calls go through `printf()` (stdout), not `fprintf(stderr, ...)`.

```c
int pipefd[2];
pipe(pipefd);
dup2(pipefd[1], STDOUT_FILENO);
dup2(pipefd[1], STDERR_FILENO);
// reader end is pipefd[0]; non-blocking read into the terminal buffer
```

Reads use `poll()` on Android (bionic libc lacks the glibc `__FD_SET_chk` symbol that `select()` resolves to). Both `select()` and `poll()` work on Mac, but `poll()` is portable across both targets.

Log dedup: identical consecutive lines are collapsed into a single entry to keep the panel readable when something spams.