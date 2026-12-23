---
id: "0e9db72a-31b0-4a28-8bdc-327507b05ab8"
name: "stderr capture pipe via dup2"
micro_summary: "dup2 pipe redirect → SIGPIPE crash. bionic lacks signal(). Learned: callback bridge > pipe."
status: "discarded"
see_also: []
scope: "Attempted to capture Doom's stdout/stderr by redirecting to a pipe via dup2. Caused SIGPIPE crash when pipe read end closed."
discard_reason: "dup2 pipe redirect causes SIGPIPE on Android bionic. Callback bridge is the correct approach."
position: 1024
---
Redirected stdout (fd 1) and stderr (fd 2) to a pipe's write end in `term_init()` to capture `printf()` output for the terminal panel:

```c
pipe(term_stderr_pipe);
dup2(term_stderr_pipe[1], 1);  // stdout → pipe
dup2(term_stderr_pipe[1], 2);  // stderr → pipe
```

**Why it crashed**: When the pipe's read end closed (e.g., during init before the game loop starts polling), subsequent `printf()` calls wrote to a pipe with no reader, sending SIGPIPE to the process. bionic libc on Android API 17 does not reliably support `signal(SIGPIPE, SIG_IGN)` or `sigaction()` — both produced "cannot locate symbol" linker errors.

**Key lesson**: For embedded Android without working signals, a callback bridge (`I_TermLog()`) is the correct approach. The parent SIGPIPE Crash node documents the working solution.