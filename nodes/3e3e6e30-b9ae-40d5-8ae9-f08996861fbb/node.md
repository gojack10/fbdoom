---
id: "3e3e6e30-b9ae-40d5-8ae9-f08996861fbb"
name: "Build & Deploy Runbook"
micro_summary: "Make targets: `make mac` / `make android`. NDK at /opt/homebrew/share/android-ndk armv7a-linux-androideabi21-clang. Deploy via scp to /data/local/bin/doom. Run wraps `stop surfaceflinger` / `start surfaceflinger` around doom. Kill via `killall doom; start surfaceflinger`. IWAD at /data/local/bin/DOOM.wad."
status: "resolved"
see_also: []
scope: "Operational commands for building, deploying, running, and killing doom on the Samsung Fascinate. Make targets (mac/android), NDK toolchain path, scp deploy paths, WAD location on device, the stop/start surfaceflinger dance, kill commands, log pull paths. The boring stuff that future-us needs reflexively and would otherwise re-derive from chat history."
position: 3072
---
## Phone

- IP: `<phone-ip>`
- Root login, passwordless via ed25519 key (already deployed)
- SSH reboot-recovery: see [SSH stack](../15680538-da3e-4f7a-9338-33953107fd5f/node.md) for the stale-PID workaround.

## Mac dev build

```bash
make mac
./doom_mac -iwad ~/Downloads/DOOM.WAD
```

Mac build produces `doom_mac` (universal binary, links against SDL2 + SDL2_ttf via Homebrew).

## Android build

```bash
make android
```

Android target uses the NDK clang at `/opt/homebrew/share/android-ndk/toolchains/llvm/prebuilt/darwin-x86_64/bin/armv7a-linux-androideabi21-clang`. The current Makefile’s C-source flags are `-DNORMALUNIX -std=gnu99 -g`; it does not pass `-fsigned-char` or `-Os`, and the target does not run `llvm-strip`.

ARM `char` defaults to unsigned, but `src/d_ticcmd.h` explicitly declares `ticcmd_t.forwardmove` and `ticcmd_t.sidemove` as `signed char`. Those field declarations, not a global compiler flag, preserve negative movement; `-fsigned-char` is absent and redundant. See [Build target](../ba2d683c-dc66-4b81-b94a-49c6a3a126eb/node.md) for the target fact.

## Deploy

```bash
scp doom root@<phone-ip>:/data/local/bin/doom
```

## WAD location on device

The IWAD lives at `/data/local/bin/DOOM.wad` (capital `DOOM.wad`). fbdoom's default `DOOMWADDIR` autodetect looks for lowercase `doom.wad`; pass `-iwad /data/local/bin/DOOM.wad` to override.

## Run — persistent (doom keeps running after ssh disconnect, this is the preferred method)

doom MUST be backgrounded with `&` to survive the ssh session ending. Without `&`, the process dies on ssh disconnect (audio stops, game dead). The two commands must be separate ssh invocations — no `&&`, no `;`. Surfaceflinger needs time to fully stop before doom maps the framebuffer.

```bash
ssh root@<phone-ip> "stop surfaceflinger"
ssh root@<phone-ip> "/data/local/bin/doom -iwad /data/local/bin/DOOM.wad &"
```

See [doom requires `&` to survive ssh disconnect](../75381035-201c-4a4e-911d-b8ad0793e187/node.md) for why.

## Kill doom

```bash
ssh root@<phone-ip> "killall doom"
```

## Restore Android UI (DO NOT do this unless user explicity asks to go back to normal) 

```bash
ssh root@<phone-ip> "start surfaceflinger"
```

## Debug log pull

Doom writes debug logs to `/data/local/tmp/*.log` (paths set at I_TermLog init). Pull via `scp root@<phone-ip>:/data/local/tmp/foo.log /tmp/` or cat over ssh.

---

### 2026-05-16 04:07 UTC

## Crash debugging via ndk-stack

When doom crashes on Android, grab the latest tombstone and decode it:

```bash

# Pull tombstone from device
ssh root@<phone-ip> "cat /data/tombstones/tombstone_XX" > /tmp/tombstone.txt

# Decode with ndk-stack (requires python3.12+ for match statement)
NDK=/opt/homebrew/Caskroom/android-ndk/29/AndroidNDK14206865.app/Contents/NDK
python3.12 "$NDK/prebuilt/darwin-x86_64/bin/ndkstack.pyz" -sym ~/projects/fbdoom < /tmp/tombstone.txt
```

This produces function name + file:line. Common crash patterns are documented in:
- [SIGPIPE Crash](../9d5f2134-0320-46b6-b6ba-ab8db7fc68fb/node.md) — SIGPIPE from broken pipe redirect
- [Double Buffering](../0a41ff40-a39d-4a0e-84a6-72d178c1f904/node.md) — SIGSEGV from buffer overflow (malloc+stride child)

---

### 2026-05-18 — Music backend build notes

Music backend is `src/device/i_android_music.c`. Builds with android target. Additional sources:
- `src/i_mus_convert.cpp` — MUS→MIDI wrapper (extern "C")
- `src/mus2midi.cpp` — MUS format parser
- `src/m_alloc.h` — M_Malloc/M_Free wrappers for tarray.h (uncommented include in `src/tarray.h`)

Flags: C++ files need `-std=c++03 -fno-exceptions`. Link with `-lm` for sinf/powf.

See [Music Backend](../815cc6c0-ac51-436a-bc5d-f88bd0da00da/node.md) for architecture.