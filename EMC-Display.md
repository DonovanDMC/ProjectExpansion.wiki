Your current emc and overall gain/loss can be displayed on screen. This is on by default, and can be turned off with the `emcDisplay` client config option.

## Moving It
Use `/pex emcdisplay` to open an editor, and drag the display wherever you want it. It snaps to the center lines unless you hold shift, and the arrow keys nudge it. Reset puts it back in the top left.

<img width="1870" height="1022" alt="Screenshot_20261126_201249" src="https://github.com/user-attachments/assets/700cdda7-af5c-4a0a-8572-3663602b97b1" width="75%">

It can also be set in the client config, with `emcDisplayPosition` picking which corner to anchor to, and `emcDisplayOffsetX` & `emcDisplayOffsetY` moving it from there.

<img src="https://user-images.githubusercontent.com/17226394/166137886-5c4395bf-c407-4ee4-9763-44563510336b.gif" width="75%">


<sub>Screenshots and testing were done in 1.16.5 with [1.0.21](https://github.com/DonovanDMC/ProjectExpansion/releases/tag/1.16.5-1.0.21).</sub>
