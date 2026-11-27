These passively generate emc, once every second. By default this goes directly into your emc. This can be changed to any amount of ticks between 1 and 200 (20 ticks per second, 20 default). To help combat lag, power flower generation is further bundled up and dispatched to ProjectE in bursts, as having too many active at one time could previously crash the game. This may cause a slight (50-150ms, 1-3 ticks) delay in processing, which will be virtually unnoticeable.

<img src="https://user-images.githubusercontent.com/17226394/166138801-9bb8a9c8-d29e-422e-ab33-2b6a6d4f0195.png" width="75%">
<hr>

## Modes
The owner can right click a power flower to see how much it's holding and switch between three modes. Anyone else is told who owns it.

<img width="604" height="327" alt="Screenshot_20261126_210320" src="https://github.com/user-attachments/assets/e4285e7a-aba9-47b3-9310-fe1e1d6a8565" width="75%">

* **Player EMC** (default): sends what it makes straight to the owner, the same as before modes existed.
* **Eject**: pushes what it makes into blocks next to it, like [relays](https://github.com/DonovanDMC/ProjectExpansion/wiki/Relays), [EMC Storage](https://github.com/DonovanDMC/ProjectExpansion/wiki/EMC-Storage) or an [EMC Link](https://github.com/DonovanDMC/ProjectExpansion/wiki/EMC-Link). Anything nothing takes stays in the flower.
* **Storage Only**: keeps what it makes, for [EMC Pipes](https://github.com/DonovanDMC/ProjectExpansion/wiki/EMC-Pipes) to take.

When the owner is offline, a flower in player mode stores what it makes and hands it over when they're back.

A [Compact Sun](https://github.com/DonovanDMC/ProjectExpansion/wiki/Compact-Sun) below a power flower multiplies what it makes.
<hr>

## Crafting
Each different tier has a different generation rate. These values can be seen as a tooltip on the item in game.

The recipes for power flowers are pretty straight forward. They take an [emc link](https://github.com/DonovanDMC/ProjectExpansion/wiki/EMC-Link), 2 [compressed collectors](https://github.com/DonovanDMC/ProjectExpansion/wiki/Collectors#compressed-collectors) & 6 [relays](https://github.com/DonovanDMC/ProjectExpansion/wiki/Relays) all of the same tier.

<img src="https://user-images.githubusercontent.com/17226394/166138882-16c4b201-3f5b-4d5a-99cb-745eb1597f99.png" width="75%">


<sub>Screenshots and testing were done in 1.16.5 with [1.0.21](https://github.com/DonovanDMC/ProjectExpansion/releases/tag/1.16.5-1.0.21).</sub>
