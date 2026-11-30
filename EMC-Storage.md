EMC Storage holds emc, like a Klein Star in block form. It keeps what it holds when it's broken, and when it's crafted into the next tier.

<img alt="All five tiers of EMC Storage placed in a row" src="images/EMC-Storage/all-tiers.png" width="400" />
<hr>

## Sides
Each side can take emc in, send it out, or be off. Use a [wrench](https://github.com/DonovanDMC/ProjectExpansion/wiki/EMC-Pipes#wrench) on a side to switch it between input, output and off, and sneak to go back a step. Every side starts as an input.

* **Input** sides take emc from anything that pushes it, like [collectors](https://github.com/DonovanDMC/ProjectExpansion/wiki/Collectors) and [relays](https://github.com/DonovanDMC/ProjectExpansion/wiki/Relays), or from an extracting [EMC Pipe](https://github.com/DonovanDMC/ProjectExpansion/wiki/EMC-Pipes).
* **Output** sides push emc into whatever is next to them, and can be extracted from by pipes.
* **Off** sides do neither, and pipes don't connect to them.

<img alt="Holding a wrench, a Basic EMC Storage&#39;s south side switched to output: &quot;South side: Output&quot;" src="images/EMC-Storage/side-modes.png" width="75%" />

A comparator reads how full it is, from 1 when there's anything in it up to 15 when it's full.
<hr>

## Tiers
| Tier | Holds | Sends out per tick |
|---|---|---|
| Basic | 1 Million | 1,024 |
| Improved | 100 Million | 65,536 |
| Advanced | 10 Billion | 4,194,304 |
| Ultimate | 1 Trillion | 268,435,456 |
| Infinity | Unlimited | Unlimited |

What each tier sends out is shared between its output sides. Both can be changed in the server config (`emcStorageCapacityBasic`, `emcStorageRateBasic` and so on).
<hr>

## Advancements
<img alt="Saving for Later" src="images/EMC-Storage/advancement.png" width="320" />

## Crafting
The basic tier takes 4 [Ianthium ingots](https://github.com/DonovanDMC/ProjectExpansion/wiki/Ianthium), 4 glass and a Klein Star Ein.

<img alt="Basic EMC Storage recipe: Ianthium ingots, glass and a Klein Star Ein" src="images/EMC-Storage/basic-recipe.png" width="244" />

Each tier after that takes the one before it, 4 Ianthium ingots and 4 of that tier's [matter](https://github.com/DonovanDMC/ProjectExpansion/wiki/Matter-&-Fuel#matter): red matter, magenta matter, blue matter, then [final star shards](https://github.com/DonovanDMC/ProjectExpansion/wiki/Stars#final-star-shard) for infinity. The emc in the old one carries over.

<img alt="Upgrading a Basic EMC Storage to Improved with Ianthium ingots and red matter" src="images/EMC-Storage/upgrade-recipe.png" width="244" />
