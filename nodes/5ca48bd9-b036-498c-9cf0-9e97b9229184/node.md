---
id: "5ca48bd9-b036-498c-9cf0-9e97b9229184"
name: "Input devices"
micro_summary: "evdev devices on the Fascinate. Touchscreen, keypad (volume/power), capacitive touchkeys. Device paths, coordinate ranges, key codes that we actually use."
status: "resolved"
see_also: []
scope: "evdev devices on the Fascinate. Touchscreen, keypad (volume/power), capacitive touchkeys. Device paths, coordinate ranges, key codes that we actually use."
position: 2048
---
| Device | Name | Use |
|--------|------|-----|
| `/dev/input/event0` | `mxt224_ts_input` | Touchscreen, 0–1023 on both axes, **unrotated** (raw_x → screen X, raw_y → screen Y) |
| `/dev/input/event7` | `aries-keypad` | Hardware buttons: `KEY_VOLUMEDOWN`, `KEY_VOLUMEUP`, `KEY_POWER`. VOLUMEDOWN is wired as FIRE. |
| `/dev/input/event8` | `cypress-touchkey` | Capacitive Home/Menu/Back. Not used by doom. |

The touchscreen emits raw absolute coordinates 0–1023 on both axes regardless of screen orientation. Map to screen pixels with `screen_x = raw_x * 480 / 1024` and `screen_y = raw_y * 800 / 1024`. Earlier attempts assumed touch coords were rotated relative to the portrait framebuffer (raw_x → screen Y); they are NOT.

To enumerate device names and capabilities on the phone: `getevent -lp`.