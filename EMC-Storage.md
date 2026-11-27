EMC Storage holds emc, like a Klein Star in block form. It keeps what it holds when it's broken, and when it's crafted into the next tier.
<img width="1870" height="1022" alt="2026-11-26_20 35 07" src="https://github.com/user-attachments/assets/179de11d-f4a4-4eb4-8ecc-9bc542b47a41" width="75%">
<hr>

## Sides
Each side can take emc in, send it out, or be off. Use a [wrench](https://github.com/DonovanDMC/ProjectExpansion/wiki/EMC-Pipes#wrench) on a side to switch it between input, output and off, and sneak to go back a step. Every side starts as an input.

* **Input** sides take emc from anything that pushes it, like [collectors](https://github.com/DonovanDMC/ProjectExpansion/wiki/Collectors) and [relays](https://github.com/DonovanDMC/ProjectExpansion/wiki/Relays), or from an extracting [EMC Pipe](https://github.com/DonovanDMC/ProjectExpansion/wiki/EMC-Pipes).
* **Output** sides push emc into whatever is next to them, and can be extracted from by pipes.
* **Off** sides do neither, and pipes don't connect to them.

<img width="1870" height="1022" alt="2026-11-26_20 36 12" src="https://github.com/user-attachments/assets/d21210c9-2022-45bd-a5ec-b73ba075d535" width="75%">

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

## Crafting
The basic tier takes 4 [Ianthium ingots](https://github.com/DonovanDMC/ProjectExpansion/wiki/Ianthium), 4 glass and a Klein Star Ein.

<img width="378" height="186" alt="Screenshot_20261126_203748" src="https://github.com/user-attachments/assets/fe357bcf-aca9-420f-b8de-a6fa4ab44c7e" width="75%">

Each tier after that takes the one before it, 4 Ianthium ingots and 4 of that tier's [matter](https://github.com/DonovanDMC/ProjectExpansion/wiki/Matter-&-Fuel#matter): red matter, magenta matter, blue matter, then [final star shards](https://github.com/DonovanDMC/ProjectExpansion/wiki/Stars#final-star-shard) for infinity. The emc in the old one carries over.

<img width="378" height="186" alt="Screenshot_20261126_203818" src="https://github.com/user-attachments/assets/e977f79e-90c0-445a-8739-80123dc30178" width="75%">

<!-- SCREENSHOT FOOTER: <sub>Screenshots and testing were done in MINECRAFT_VERSION with [MOD_VERSION](https://github.com/DonovanDMC/ProjectExpansion/releases/tag/MINECRAFT_VERSION-MOD_VERSION).</sub> -->
