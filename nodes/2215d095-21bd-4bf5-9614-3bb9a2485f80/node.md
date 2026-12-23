---
id: "2215d095-21bd-4bf5-9614-3bb9a2485f80"
name: "SFX name lookup corruption"
micro_summary: "I_GetSfxLumpNum uses & ~0x20 to uppercase sfx names, which corrupts non-ASCII bytes (control chars, high bytes). Caused missing sounds: posit2, bgsit1, podth1, etc. Fix: check if ch is in 'a'-'z' range before uppercasing."
status: "resolved"
see_also: []
scope: "I_GetSfxLumpNum uses & ~0x20 to uppercase sfx names, which corrupts non-ASCII bytes (control chars, high bytes). Caused missing sounds: posit2, bgsit1, podth1, etc. Fix: check if ch is in 'a'-'z' range before uppercasing."
position: 6144
---
## 2026-05-17 — Discovery

I_GetSfxLumpNum uses `& ~0x20` to uppercase sfx names for WAD lump lookup:
```
name[2 + i] = (char)(sfxinfo->name[i] & ~0x20);
```
This bit-flips byte 0x20 (space) to 0x00, and corrupts non-ASCII bytes (control chars, high bytes > 127). Caused lump lookup failures for sfx names containing non-printable characters: posit2, bgsit1, bgsit2, posit1, posit3, podth1.

Fix: check if the byte is in ASCII 'a'-'z' range before uppercasing:
```
unsigned char ch = (unsigned char)sfxinfo->name[i];
if (ch >= 'a' && ch <= 'z') ch = ch - 32;
name[2 + i] = (char)ch;
```