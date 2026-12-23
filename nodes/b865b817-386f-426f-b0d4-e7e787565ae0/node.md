---
id: "b865b817-386f-426f-b0d4-e7e787565ae0"
name: "Agent Conventions"
micro_summary: "Six behavioral rules forked from Local LLM Inference: measure before theorize, diagnosis before solution, validate premise before architecture, prefer microbenchmark, synthesize before proposing, never propose without one-sentence WHY. Plus project-specific: use todo_create not sifttext_create_tree for in-session task tracking."
status: "in_progress"
see_also: [{"target": "ad54cde8-a4cf-4dc7-b29b-76afb7e14930", "reason": "Source node this Agent Conventions was forked from. Cross-tree reference for the original six rules and their derivation context."}]
scope: "Anti-patterns and behavioral rules. Forked from the Agent Conventions node in the Local LLM Inference tree. Read after Project Rules on every session. Measure before theorize, diagnosis before solution, validate premise, prefer microbenchmark, synthesize before proposing, never propose without one-sentence WHY."
position: 1024
---
## Agent Conventions

[Debug and Speed Up](../5f6bd14c-edb5-4db6-bf92-ecb1e68e4abd/node.md) owns the shared measurement-first rules, diagnosis before fixes and the causal WHY. The original DDTree source is retained there; this node keeps Android DOOM-specific evidence only.

### Project-specific anti-patterns

(Append below as discovered in this project's session work.)

**Use `todo_create` for in-session task tracking, not `sifttext_create_tree`.** Trees are persistent memory across sessions. Todo lists are within-session work tracking. Confusing the two clutters the tree with ephemera that should disappear when the session ends.

---

### 2026-05-16 04:07 UTC

### Android crash debugging: ndk-stack before theorizing

When doom crashes on Android, run ndk-stack against the tombstone BEFORE opening code files to theorize. The tombstone gives function name + file:line, which is more precise than code-reading.

Wrong: "The crash might be in I_FinishUpdate because we're writing to fb_back..."

Right: `python3.12 ndkstack.pyz -sym builddir < tombstone` → "SIGPIPE at I_SetPalette:558 (printf)." One command kills a thousand theories.

Workflow: see [Build & Deploy Runbook](../3e3e6e30-b9ae-40d5-8ae9-f08996861fbb/node.md) Crash debugging section.

---

### 2026-05-22 05:31 UTC

### 2026-05-21 — LCD backlight check before rendering diagnosis

When the game looks "super dark" or "only bright pixels visible" on the Fascinate, **check the LCD backlight before touching rendering code.**

Wrong: spending an hour probing `screens[0]`, adding memsets, theorizing about Doom's column renderer — all because the screen looked dark.

Right: `cat /sys/devices/platform/s3cfb/spi_gpio.3/spi_master/spi3/spi3.0/backlight/s5p_bl/brightness` → if it's `0`, the backlight is off. Fix: `echo 200 > /sys/devices/platform/s3cfb/spi_gpio.3/spi_master/spi3/spi3.0/backlight/s5p_bl/brightness` (max is 255).

The backlight can go to 0 from device sleep, surfaceflinger restarts, or apparently just on its own. This cost us an entire session of dark-screen debugging. **Always check brightness as the first step when the display looks wrong.**

---

### 2026-05-25 — doom restart sequence (updated)

**Root cause of display inconsistency:** s3cfb window power for fb0 stays OFF after surfaceflinger stops (surfaceflinger switches to fb2/fb3 for overlay composition). doom writes to fb0 but LCD shows stale fb2 content. **Fixed in code:** `I_InitGraphics()` now enables `[fb0] on` via `/sys/devices/platform/s3cfb/win_power`.

Full restart sequence — **3 separate tool calls, in order**:
```
# 1. Kill doom and stop surfaceflinger (SEPARATE call)
ssh root@<phone-ip> "killall doom 2>/dev/null; stop surfaceflinger"

# 2. Brief pause (SEPARATE call) — surfaceflinger needs ~1s to release fb resources
sleep 1

# 3. Launch doom backgrounded (SEPARATE call)
ssh root@<phone-ip> "/data/local/bin/doom -iwad /data/local/bin/DOOM.wad &"
```

**No longer needed:** the 12-second `start surfaceflinger` wait. The s3cfb window fix is self-contained in doom's init code. A 1-second wait after `stop surfaceflinger` is sufficient for fb resource release.

**NEVER chain commands with `&&` or `;`.** Each step MUST be a separate bash tool call.

doom MUST run with `&` to survive the ssh session ending. Without `&`, the process dies on ssh disconnect.

**Anti-pattern:** `sleep 1 && ssh "stop surfaceflinger" && ssh "doom &"` — THIS IS WRONG. The `&&` chains everything into one call. If the SSH connection drops mid-chain, surfaceflinger stays stopped and doom never starts.

### 2026-05-22 — doom MUST run with `&` on device

When starting doom via ssh, the process MUST be backgrounded with `&`, otherwise it dies when the ssh session ends (command timeout or disconnect). Without `&`, you'll hear audio briefly then silence — doom is dead even though surfaceflinger is stopped and the framebuffer is ready.

Wrong: `ssh root@<phone-ip> "/data/local/bin/doom -iwad /data/local/bin/DOOM.wad"` → process dies on ssh disconnect

Right: `ssh root@<phone-ip> "/data/local/bin/doom -iwad /data/local/bin/DOOM.wad &"` → process survives ssh disconnect

**NEVER chain commands with `&&` or `;`.** Each step MUST be a separate bash tool call. Using `&&` chains means if one step fails silently, the next step runs on a broken state (e.g., surfaceflinger didn't actually stop before doom tries to map the framebuffer).

**CRITICAL: After killing doom and restarting surfaceflinger, wait ~10 seconds (separate `sleep` call) before stopping surfaceflinger again and launching doom.** Without this wait, doom will start but audio/display may fail (framebuffer not ready, AudioFlinger still reinitializing).

Full restart sequence — **5 separate tool calls, in order**:
```

# 1. Kill doom and restart surfaceflinger
ssh root@<phone-ip> "killall doom 2>/dev/null; start surfaceflinger"

# 2. Wait for surfaceflinger to fully initialize (SEPARATE call)
sleep 12

# 3. Stop surfaceflinger so doom can grab the framebuffer (SEPARATE call)
ssh root@<phone-ip> "stop surfaceflinger"

# 4. Brief pause (SEPARATE call)
sleep 2

# 5. Launch doom backgrounded (SEPARATE call)
ssh root@<phone-ip> "/data/local/bin/doom -iwad /data/local/bin/DOOM.wad &"
```

**Anti-pattern:** `sleep 10 && ssh "stop surfaceflinger" && sleep 1 && ssh "doom &"` — THIS IS WRONG. The `&&` chains everything into one call. If the SSH connection drops mid-chain, surfaceflinger stays stopped and doom never starts (or starts with no framebuffer).