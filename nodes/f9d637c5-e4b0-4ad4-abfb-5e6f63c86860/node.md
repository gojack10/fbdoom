---
id: "f9d637c5-e4b0-4ad4-abfb-5e6f63c86860"
name: "sigaction required on Gingerbread bionic"
micro_summary: "Fix SIGPIPE crash using sigaction instead of signal() on Android Gingerbread"
status: "resolved"
see_also: []
scope: "Fix SIGPIPE crash using sigaction instead of signal() on Android Gingerbread"
position: 2048
---
signal() symbol not available on Gingerbread bionic libc — binary fails to link with "cannot locate symbol signal".

Fix: replace signal(SIGPIPE, SIG_IGN) with sigaction():
```c
struct sigaction sa;
memset(&sa, 0, sizeof(sa));
sa.sa_handler = SIG_IGN;
sigaction(SIGPIPE, &sa, NULL);
```

Implemented in setup_sigpipe() in i_fb_video.c. Binary links and runs cleanly.

WARNING: never use signal() on this device — always use sigaction().