These passively generate emc, once every second. By default this goes directly into your emc. This can be changed to any amount of ticks between 1 and 200 (20 ticks per second, 20 default). To help combat lag, power flower generation is further bundled up and dispatched to ProjectE in bursts, as having too many active at one time could previously crash the game. This may cause a slight (50-150ms, 1-3 ticks) delay in processing, which will be virtually unnoticeable.

<img alt="Every tier of power flower placed together" src="images/Power-Flowers/all-tiers.png" width="400" />
<hr>

## Modes
The owner can right click a power flower to see how much it's holding and switch between three modes. Anyone else is told who owns it.

<img alt="A Basic Power Flower's menu: its owner, stored EMC, generation and the Mode: Player EMC button" src="images/Power-Flowers/menu.png" width="352" />

* **Player EMC** (default): sends what it makes straight to the owner, the same as before modes existed.
* **Eject**: pushes what it makes into blocks next to it, like [relays](https://github.com/DonovanDMC/ProjectExpansion/wiki/Relays), [EMC Storage](https://github.com/DonovanDMC/ProjectExpansion/wiki/EMC-Storage) or an [EMC Link](https://github.com/DonovanDMC/ProjectExpansion/wiki/EMC-Link). Anything nothing takes stays in the flower.
* **Storage Only**: keeps what it makes, for [EMC Pipes](https://github.com/DonovanDMC/ProjectExpansion/wiki/EMC-Pipes) to take.

When the owner is offline, a flower in player mode stores what it makes and hands it over when they're back.

A [Compact Sun](https://github.com/DonovanDMC/ProjectExpansion/wiki/Compact-Sun) below a power flower multiplies what it makes.
<hr>

## Advancements
<img alt="The REAL Power Flower and Final Power Flower" src="images/Power-Flowers/advancements.png" width="320" />

## Crafting
Each different tier has a different generation rate. These values can be seen as a tooltip on the item in game.

The recipes for power flowers are pretty straight forward. They take an [emc link](https://github.com/DonovanDMC/ProjectExpansion/wiki/EMC-Link), 2 [compressed collectors](https://github.com/DonovanDMC/ProjectExpansion/wiki/Collectors#compressed-collectors) & 6 [relays](https://github.com/DonovanDMC/ProjectExpansion/wiki/Relays) all of the same tier.

<img alt="Power flower recipe: compressed collectors, an EMC Link and relays of the same tier" src="images/Power-Flowers/recipe.png" width="244" />
