---
id: "90e94040-bdf5-4b2f-a1e4-e873c46dacdf"
name: "LCD backlight at zero dark screen red herring"
micro_summary: "Samsung Fascinate LCD backlight can drop to 0/255, making the display appear completely dark even though doom is rendering correctly to the framebuffer."
status: "resolved"
see_also: []
scope: "Samsung Fascinate LCD backlight can drop to 0/255, making the display appear completely dark even though doom is rendering correctly to the framebuffer."
position: 1024
---
Symptom: game audio works, can see "bright pixels" moving, but screen is super dark. Initial diagnosis: rendering bug. Actual cause: LCD backlight at 0.

Path: /sys/devices/platform/s3cfb/spi_gpio.3/spi_master/spi3/spi3.0/backlight/s5p_bl/brightness
Max value: 255, working value: 200
Fix: echo 200 > $PATH

Can happen from device sleep, surfaceflinger restarts, or apparently on its own. Check brightness BEFORE theorizing about rendering — saved an entire session of wrong-direction debugging.