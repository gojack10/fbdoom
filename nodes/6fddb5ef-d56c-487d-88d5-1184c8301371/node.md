---
id: "6fddb5ef-d56c-487d-88d5-1184c8301371"
name: "Debug Terminal Panel"
micro_summary: "Shoulder-surf-worthy panel below game viewport. FPS/CPU%/RAM header + scrolling event log of gameplay and technical events. Streamed via I_TermLog callback bridge that keeps game code backend-independent. Captures both stdout and stderr (Doom uses printf, not fprintf-stderr)."
status: "in_progress"
see_also: []
scope: "Shoulder-surf-worthy panel below the game viewport. SDL_ttf or bitmap header showing FPS/CPU%/RAM, plus a scrolling event log of gameplay and technical events streamed via the I_TermLog callback bridge. Both backends render it; data sources differ per platform."
warnings: "Migration review: cloud status resolved had no authored content; original status remains in source history."
position: 4096
---
