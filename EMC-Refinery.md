The EMC Refinery refines materials with emc, like [Ianthium](https://github.com/DonovanDMC/ProjectExpansion/wiki/Ianthium).
<!-- SCREENSHOT: The EMC Refinery placed in the world, lit up while refining, with a relay or pipe next to it. width="75%" -->
<hr>

## Usage
Put what you want to refine in the input slot, and give it emc. The emc is paid a bit at a time while it works, and the block lights up while it's refining.

It can get emc from:
* A Klein Star (or any other item that holds emc) in its star slot
* An [EMC Pipe](https://github.com/DonovanDMC/ProjectExpansion/wiki/EMC-Pipes)
* Anything next to it that pushes emc out, like a [collector](https://github.com/DonovanDMC/ProjectExpansion/wiki/Collectors) or [relay](https://github.com/DonovanDMC/ProjectExpansion/wiki/Relays)

<!-- SCREENSHOT: The refinery's menu mid refine, showing the input, output and star slots, the progress, the stored emc and the recipe's cost. width="75%" -->

It keeps a buffer of up to 1 Million emc, so it can keep going for a bit when nothing is supplying it. Hoppers and pipes can put things in the input and star slots, and take finished items out of the output.

Its recipes show in JEI and EMI.
<!-- SCREENSHOT: The Refining category in JEI or EMI. width="75%" -->
<hr>

## Recipes
Recipes are data driven, so modpacks and datapacks can add their own. See the [README](https://github.com/DonovanDMC/ProjectExpansion#refining-recipes) for the format.

ProjectE values what a refining recipe makes with the recipe's emc cost included. On 1.21.1 that can be turned off with the Refining Mapper's `include_emc_cost` option in ProjectE's mapping config, and on older versions with the `refiningMapperIncludesEmcCost` server config option.
<hr>

## Crafting
Takes 4 dark matter, 4 redstone blocks and a dark matter furnace.

```
D R D
R F R
D R D
```
<sub>D: dark matter, R: redstone block, F: dark matter furnace</sub>
<!-- SCREENSHOT: The EMC Refinery recipe, to replace the text grid above. width="75%" -->

<!-- SCREENSHOT FOOTER: <sub>Screenshots and testing were done in MINECRAFT_VERSION with [MOD_VERSION](https://github.com/DonovanDMC/ProjectExpansion/releases/tag/MINECRAFT_VERSION-MOD_VERSION).</sub> -->
