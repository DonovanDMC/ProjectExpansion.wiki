EMC Pipes move emc between anything that stores it, like [collectors](https://github.com/DonovanDMC/ProjectExpansion/wiki/Collectors), [relays](https://github.com/DonovanDMC/ProjectExpansion/wiki/Relays), [EMC Storage](https://github.com/DonovanDMC/ProjectExpansion/wiki/EMC-Storage), [power flowers](https://github.com/DonovanDMC/ProjectExpansion/wiki/Power-Flowers), condensers, [EMC Links](https://github.com/DonovanDMC/ProjectExpansion/wiki/EMC-Link) and the [EMC Refinery](https://github.com/DonovanDMC/ProjectExpansion/wiki/EMC-Refinery).

<img alt="An EMC Pipe running from a collector to a Condenser MK3" src="images/EMC-Pipes/pipe-network.png" width="388" />
<hr>

## Connecting
Pipes connect to each other and to anything next to them that stores emc, but nothing moves until a side is set to extract.

* Use a [wrench](#wrench) on a pipe's side to make it extract from the block it's facing. Use it again to go back to a normal side.
* Sneak and use a wrench on a side to disconnect it, and again to connect it back up.

An extracting side pulls emc out of the block it faces and hands it to everything else connected to the pipes. Blocks that push emc out on their own, like collectors and relays, can also push straight into an extracting side, the same as with Pipez's energy pipes.

<img alt="Holding a wrench, a pipe extracting from a collector, with the larger hitboxes shown while holding a wrench" src="images/EMC-Pipes/extracting-side.png" width="75%" />

Extracting sides only give, so a block next to one is never sent emc through it. EMC Links only ever take emc in, so they can't be extracted from.
<hr>

## Settings
Use an extracting side (with anything but a wrench) to open its settings. Each extracting side has its own settings and its own upgrade slot.

<img alt="An extracting side's settings: Rate 65,536 emc/t, Redstone: Ignored, Distribution: Round Robin, and its upgrade slot" src="images/EMC-Pipes/settings-menu.png" width="352" />

* **Rate**: how much emc the side can move each tick, which comes from its upgrade.
* **Redstone**: ignored, on when powered, off when powered, or always off. Needs at least a basic upgrade.
* **Distribution**: where the emc goes first. Nearest, furthest, random, or round robin (shared out evenly). Needs at least an improved upgrade.

| Upgrade | EMC per tick |
|---|---|
| None | 16 |
| Basic | 1,024 |
| Improved | 65,536 |
| Advanced | 4,194,304 |
| Ultimate | 268,435,456 |
| Infinity | Unlimited |

The rates can be changed in the server config (`emcPipeRate`, `emcPipeRateBasic` and so on). Pipez's upgrades work in their place.
<hr>

## Advancements
<img alt="A Series of Tubes, Picking Up the Pace, To Infinity and Right Tool for the Job" src="images/EMC-Pipes/advancements.png" width="320" />

## Crafting
### EMC Pipe
Makes 8, from 6 glass, 2 [Ianthium ingots](https://github.com/DonovanDMC/ProjectExpansion/wiki/Ianthium) and a ProjectE relay mk1.

<img alt="EMC Pipe recipe: glass, Ianthium ingots and a relay mk1, making 8" src="images/EMC-Pipes/pipe-recipe.png" width="244" />

### Upgrades
Each upgrade takes the one before it (an EMC Pipe for the basic upgrade), 4 Ianthium ingots and 4 of that tier's [matter](https://github.com/DonovanDMC/ProjectExpansion/wiki/Matter-&-Fuel#matter): dark matter, red matter, magenta matter, blue matter, then [final star shards](https://github.com/DonovanDMC/ProjectExpansion/wiki/Stars#final-star-shard) for infinity.

<img alt="Basic pipe upgrade recipe: an EMC Pipe surrounded by Ianthium ingots and dark matter" src="images/EMC-Pipes/upgrade-recipe.png" width="244" />

### Wrench
Made from 4 Ianthium ingots. Wrenches from other mods work on pipes too.

<img alt="Wrench recipe: four Ianthium ingots" src="images/EMC-Pipes/wrench-recipe.png" width="244" />
