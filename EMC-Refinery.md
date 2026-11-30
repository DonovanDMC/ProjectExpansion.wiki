The EMC Refinery refines materials with emc, like [Ianthium](https://github.com/DonovanDMC/ProjectExpansion/wiki/Ianthium).

<img alt="The EMC Refinery lit up while refining, with a collector beside it" src="images/EMC-Refinery/block.png" width="400" />
<hr>

## Usage
Put what you want to refine in the input slot, and give it emc. The emc is paid a bit at a time while it works, and the block lights up while it's refining.

It can get emc from:
* A Klein Star (or any other item that holds emc) in its star slot
* An [EMC Pipe](https://github.com/DonovanDMC/ProjectExpansion/wiki/EMC-Pipes)
* Anything next to it that pushes emc out, like a [collector](https://github.com/DonovanDMC/ProjectExpansion/wiki/Collectors) or [relay](https://github.com/DonovanDMC/ProjectExpansion/wiki/Relays)

<img alt="The refinery's menu refining 16 raw Ianthium, with a klein star in the star slot and a cost of 64 EMC" src="images/EMC-Refinery/menu.png" width="352" />

It keeps a buffer of up to 1 Million emc, so it can keep going for a bit when nothing is supplying it. Hoppers and pipes can put things in the input and star slots, and take finished items out of the output.

Its recipes show in JEI and EMI.
<!-- SCREENSHOT: The Refining category in JEI or EMI. width="75%" -->
<hr>

## Recipes
Recipes are data driven, so modpacks and datapacks can add their own. See the [README](https://github.com/DonovanDMC/ProjectExpansion#refining-recipes) for the format.

ProjectE values what a refining recipe makes with the recipe's emc cost included. On 1.21.1 that can be turned off with the Refining Mapper's `include_emc_cost` option in ProjectE's mapping config, and on older versions with the `refiningMapperIncludesEmcCost` server config option.
<hr>

## Advancements
<img alt="Refined Tastes" src="images/EMC-Refinery/advancement.png" width="320" />

## Crafting
Takes 4 dark matter, 4 redstone blocks and a dark matter furnace.

<img alt="EMC Refinery recipe: a dark matter furnace surrounded by dark matter and redstone blocks" src="images/EMC-Refinery/recipe.png" width="244" />
