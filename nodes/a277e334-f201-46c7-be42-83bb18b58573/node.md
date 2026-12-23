---
id: "a277e334-f201-46c7-be42-83bb18b58573"
name: "SDL_ttf integration"
micro_summary: "Mac terminal text renders via SDL_ttf (FreeType-backed). Loads Monaco from the system, falls back to Menlo. Line height comes from TTF_FontHeight(). Replaced the hand-rolled bitmap font that was used initially on Mac (corrupted glyphs). Android still uses a separate bitmap font path which IS corrupted — see [[Open: Android font corruption]]."
status: "resolved"
see_also: []
scope: "Mac terminal text renders via SDL_ttf (FreeType-backed). Loads Monaco from the system, falls back to Menlo. Line height comes from TTF_FontHeight(). Replaced the hand-rolled bitmap font that was used initially on Mac (corrupted glyphs). Android still uses a separate bitmap font path which IS corrupted — see [[Open: Android font corruption]]."
position: 2048
---
Mac terminal text rendered via `SDL_ttf` (FreeType-backed wrapper over SDL2). Linked via Homebrew's `SDL2_ttf` package. Loads `Monaco.ttf` from the system, falls back to `Menlo` if unavailable. Line height comes from `TTF_FontHeight()` (dynamic, not hard-coded), which keeps rendering crisp at any font size.

Replaced the hand-rolled bitmap font that was initially used on this backend (corrupted glyphs even after programmatic Python generation of the bitmap). C has no built-in fonts; SDL_ttf is the cleanest available path on Mac.

Linker flags: `-lSDL2 -lSDL2_ttf`. Build flag: ensure `-I/opt/homebrew/include` for the headers.

**Android does NOT use SDL_ttf** — it has no SDL dependency and still uses a hand-rolled bitmap font path, which is currently corrupted. See [Open: Android font corruption](../76d80203-1f71-46a2-ada6-e12767328685/node.md) for that open thread.