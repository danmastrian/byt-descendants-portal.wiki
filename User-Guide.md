# Home Screen

When the system has finished starting up, the home screen will be displayed.

```
[READY] - Mode 0 LOCK

 Bright   255 (100%)
 DMX Ch   374 - 381 *
 DMX Lag   42 ms     
 Render    83 fps
 Status    DMX ---
Press [OK] for menu
```

The first line has a spinning indicator to show that the main event loop is running, and the word 'READY' will toggle between normal and inverted colors.
It also shows the current operating mode of the system, and the word `LOCK` if the system is locked.

The `Bright` line shows the configured LED brightness level (0-255 and 0%-100%).

The `DMX Ch` line shows the DMX channel footprint of the system. Start and end channels are inclusive.
The `*` character after the channel range will toggle on/off every time a complete set of DMX universe data is received,
which indicates whether the system is properly connected to the DMX bus.

The `DMX Lag` line shows the average duration between receiving updates of the DMX universe data.
This shows how responsive the system should be to DMX control. This should be < 50 msec.

The `Render` line shows how many frames per second the system is currently generating.
This indicates how frequently the LED display can be updated. This should be no less than 30 fps and ideally > 60 fps.

The `Status` line shows the currently-active animation or other rendering status.

If the system is unlocked, pressing `OK` will open the main menu, which allows you to select other screens described below.

If the system is locked, pressing `OK` will prompt you to enter the unlock code.

# Run Show

When the system is in manual mode, animations can be cued manually from the `RUN SHOW` screen.

On the `RUN SHOW` screen, the buttons behave as follows:

|Button|Description|
|------|-----------|
|BACK|If an animation is running, switch to the 'Close Portal' animation<br/>If no animation is running, hold to exit `RUN SHOW` mode.|
|LEFT|Auradon: start or switch-to animation|
|RIGHT|Isle: start or switch-to animation|
|OK|Finale: start or switch-to animation|

# DMX Dump

Displays DMX channel values. The first page shows the DMX channels currently in use by the system.
Pressing `LEFT` or `RIGHT` will cycle through all channels in the DMX universe.

A `*` character on the first line toggles on/off every time a packet of DMX data is received from the DMX receiver microcontroller.

# DMX Channel

Sets the first DMX channel used by the system. If the selected channel is C, the DMX footprint will be:

|Channel|Label|Notes|
|-------|-----------|------|
|C|Effect Trigger|[0-9] = Idle (Close Portal)<br/>[10-19] = Auradon<br/>[20-29] = Isle of the Lost<br/>[30-39] = Finale (rainbow)<br/>[250-255] = Manual RGB|
|C+1|Master Brightness|Intensity: 0-255|
|C+2|Rotation Speed|n * 10 pixels/sec (nominal: 29)|
|C+3|Flash Brightness|Intensity: 0-255|
|C+4|R|0-255|
|C+5|G|0-255|
|C+6|B|0-255|
|C+7|W|0-255|

## Caveats

- `Effect Trigger` and `Rotation Speed` *do not* respond well to fading or gradual transitions.
- `Effect Trigger` expects discrete start/stop signals.
- `Rotation Speed` changes result in recalculation of pixel values at each time `t`, which can result in discontinuous or jarring visual transitions.
- Both channels should be set to discrete values during a cue while LEDs are disabled, and channel values should *not* vary continuously as a function of time.

# LED Brightness

Sets the maximum brightness of the LEDs. The dimmest value is 5 and the brightest is 255.
This value can be increased or decreased in increments of 5.

# Mode

Sets the operating mode of the system.

|Mode|Name|Description|
|-------|-----------|----|
|0|Idle|LEDs off|
|1|Test|Displays a test pattern|
|2|Manual Normal|Use 'Run Show' to manually trigger effects|
|3|Manual Sensory|Use 'Run Show' to manually trigger effects; output is limited to be sensory-friendly|
|4|DMX|System is controlled via DMX|

# Lock Interface

Press `OK` to lock the system to prevent settings from being changed.
When locked, only the home screen will be available, the word `LOCK` will appear in the upper-right corner, and a code will be required to unlock the system.
