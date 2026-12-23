---
id: "1c81aa9b-7445-4a45-8ecb-5f3cfa9ecadf"
name: "WAD Sound Format"
micro_summary: "What is the DOOM WAD sound lump naming convention and data format?"
status: "in_progress"
see_also: []
scope: "What is the DOOM WAD sound lump naming convention and data format?"
position: 1024
---
DOOM digital sound lumps use "DS" + uppercase sfx name: pistol→DSPISTOL, shotgn→DSSHOTGN, etc. DP lumps are separate digitized parameter blocks (compressed/delta-encoded, small). DS lumps are raw 8-bit unsigned PCM starting at byte 0 — no 8-byte header. Discovered by hex-dumping WAD directory (fbdoom filelump_t: filepos[4]+size[4]+name[8]) and inspecting DSPISTOL bytes (03 00 11 2b... not 11 2b 00 00 for rate=11025).