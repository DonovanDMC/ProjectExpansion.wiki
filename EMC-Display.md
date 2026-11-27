Your current emc and overall gain/loss can be displayed on screen. This is on by default, and can be turned off with the `emcDisplay` client config option.

## Moving It
Use `/pex emcdisplay` to open an editor, and drag the display wherever you want it. It snaps to the center lines unless you hold shift, and the arrow keys nudge it. Reset puts it back in the top left.

<img alt="The /pex emcdisplay editor, dragging the display along the center line, with Reset, Done and Cancel buttons" src="images/EMC-Display/editor.png" width="75%" />

It can also be set in the client config, with `emcDisplayPosition` picking which corner to anchor to, and `emcDisplayOffsetX` & `emcDisplayOffsetY` moving it from there.

<img alt="The EMC display in the top left, showing the current EMC and how much is being gained each second" src="images/EMC-Display/display.gif" width="75%" />
