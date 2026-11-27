The transmutation interface can enable your terminal from various storage mods (like AE2) to take advantage of your learned items. It can also import items from this system to keep it nice and tidy.

Simply connect it to your system with whatever your mod uses (a storage bus for AE2) and watch it work. Items with an [EMC Lock](https://github.com/DonovanDMC/ProjectExpansion/wiki/EMC-Lock) are refused, so they stay in your system.

<img alt="A Transmutation Interface connected to a storage network" src="images/Transmutation-Interface/connected-to-storage.png" width="75%" />
<hr>

## Limits

They are not limited in export/import speed, or the number of exported items. The only restriction on the number of items they can output is the 32 bit integer limit, and this is well over 2 Billion (configurable), and unavoidable.

<img alt="A storage terminal showing learned items, with stone listed as 2,147,483,647 stored" src="images/Transmutation-Interface/terminal.png" width="75%" />
<hr>

## NBT Filtering
By default, transmutation interfaces will ignore items if they have any nbt values (enchantments, damage, etc). This filtering can be turned off by shift right clicking on the block with a Philosopher's Stone. The block will have a blue center when filtering is disabled. Shift right click again to toggle the filter back on.

<img alt="A Transmutation Interface with its NBT filter disabled by a philosopher's stone, shown by a blue center" src="images/Transmutation-Interface/nbt-filter-disabled.png" width="45%" />&nbsp;<img alt="A Transmutation Interface with its NBT filter enabled again" src="images/Transmutation-Interface/nbt-filter-enabled.png" width="45%" />

<hr>

## Advancements
<img alt="Transmutation in your computers??" src="images/Transmutation-Interface/advancement.png" width="426" />

## Crafting
There is only a single block, no tiers. This takes 4 final [emc links](https://github.com/DonovanDMC/ProjectExpansion/wiki/EMC-Link), 4 energy condener mk2, and a [final star shard](https://github.com/DonovanDMC/ProjectExpansion/wiki/Stars#final-star-shard). 

<img alt="Transmutation Interface recipe: final EMC Links, condenser mk2s and a final star shard" src="images/Transmutation-Interface/recipe.png" width="244" />
