---
id: "a4b0b4dd-7d37-4362-8847-4cd1b72c5975"
name: "Mac SDL backend"
micro_summary: "SDL2 video backend at src/device/i_sdl_video.c. Built for dev-loop iteration on Mac. Renders to an internal 480×800 buffer matching the phone exactly, then scales to a 640×1067 SDL window. Uses SDL_ttf for terminal font."
status: "in_progress"
see_also: []
scope: "SDL2 video backend at src/device/i_sdl_video.c. Built for dev-loop iteration on Mac. Renders to an internal 480×800 buffer matching the phone exactly, then scales to a 640×1067 SDL window. Uses SDL_ttf for terminal font."
warnings: "`ru_maxrss` units differ across platforms: BYTES on macOS, KILOBYTES on Linux/Android. The RAM display code must use `__APPLE__` conditional — see the FPS/CPU/RAM header child for the exact code.\n`getrusage()` CPU% is per-process per single core. If doom shows 75% in our terminal but Activity Monitor shows 9% on a multi-core Mac, both are correct — Activity Monitor reports system-wide percentage, getrusage reports per-process single-core. Not a bug; do not \"fix\" by dividing by core count without documenting the change."
position: 2048
---
SDL2 video backend for Mac dev iteration at `src/device/i_sdl_video.c`. The Mac build exists primarily because device round-trip cost (build → scp → ssh stop surfaceflinger → run → observe) is too slow for tight rendering/input loops. With substrate parity (internal 480×800 buffer), visual bugs reproduce on Mac.

Inputs map: keyboard arrows for joystick axes, Enter/Space/Escape for action buttons, mouse click for on-screen buttons + joystick. The vol-down=FIRE binding maps to a keyboard key on Mac.

Fonts use SDL_ttf (FreeType-backed) loading Monaco, falling back to Menlo. Replaced the initial hand-rolled bitmap font on this backend.

CPU% on Mac uses `getrusage()` (per-process, single-core delta). RAM uses `ru_maxrss` with the macOS bytes-vs-Linux-KB unit conversion. Both flow into the terminal panel header.

Crash debugging on Mac: `lldb` is the answer. Pipe commands via heredoc for non-interactive use.