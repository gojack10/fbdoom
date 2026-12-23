---
id: "801ee854-bf59-4afb-8ad5-0bb293b0b33c"
name: "Touch Input Saga"
micro_summary: "Multitouch dead-end on mxt224_ts driver (one finger/frame, tid=0 reused, BTN_TOUCH never 1, no finger-up event). Four discarded approaches in children. Pivoted to vol-down=FIRE physical button + single-finger virtual joystick + strafe buttons. USE dual-posts space+enter when menuactive. Do not reopen."
status: "in_progress"
see_also: []
scope: "The multitouch dead-end and the pivot that closed it. Four approaches tried and discarded due to mxt224_ts driver pathology. Resolution: vol-down physical button = FIRE, single-finger virtual joystick handles movement+turn, strafe buttons on right, USE dual-posts space+enter when menuactive. This subtree exists as a graveyard map so future-us does not re-attempt true multitouch on this device."
warnings: "BTN_TOUCH never fires as 1 on mxt224_ts. Don't write code that waits for BTN_TOUCH=1 to register a press — it'll never happen. Use position changes / ABS_MT_TRACKING_ID transitions / position-disappearance instead."
position: 3072
---
## Resolution: route around the kernel

Multitouch on the mxt224_ts driver is unfixable at the application layer. Every plausible application-layer approach has been tried and discarded — read the four discarded children for the failure pattern of each attempt. The pathology common to all: one finger per frame emitted, `tracking_id=0` reused for every finger, `BTN_TOUCH` never fires as 1, and no proper finger-up event ever arrives.

The shipped layout uses one finger on the touchscreen at a time plus the physical volume-down button for the most contention-prone action (FIRE):

- **Virtual joystick** (bottom-left, 168px circle): drag to move + turn. Single finger. X axis → turn left/right, Y axis → forward/back.
- **STRAFE L / STRAFE R** (bottom-right buttons): single-finger, occasional taps.
- **MENU / MAP / USE** (top-right action buttons): single-finger, occasional taps.
- **FIRE = volume-down hardware button**: zero touchscreen contention, can be held while joystick is active. Implemented via evdev on `event7` (aries-keypad) reading `KEY_VOLUMEDOWN`.
- **USE in menu**: dual-posts space + enter when `menuactive` is true, so the same button selects menu items.

## Don't reopen this

Future-us will be tempted to "fix multitouch properly." The four discarded children are a graveyard map — every plausible application-layer approach has been tried. If true multitouch becomes necessary, the path is replacing the kernel driver, not rewriting our input layer.

## Don't reopen this

Future-us will be tempted to "fix multitouch properly." The four discarded children are a graveyard map — every plausible application-layer approach has been tried. If true multitouch becomes necessary, the path is replacing the kernel driver, not rewriting our input layer.