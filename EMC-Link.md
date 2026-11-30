A very useful block. These can be used to import both emc & items, and export items & fluids.

<img alt="Every tier of EMC Link placed together" src="images/EMC-Link/all-tiers.png" width="400" />
<hr>

## Importing EMC

To import emc, simply place a block that generates emc nearby, or connect an [EMC Pipe](https://github.com/DonovanDMC/ProjectExpansion/wiki/EMC-Pipes). All 6 sides work. (shown: [Collectors](https://github.com/DonovanDMC/ProjectExpansion/wiki/Collectors))

EMC Links only take emc in, it goes straight to the owner, so pipes can't extract from them.

<img alt="An EMC Link surrounded by collectors, which push their EMC into it" src="images/EMC-Link/importing-emc.png" width="340" />
<hr>

## Importing Items
To import items, simply push the items into the block via hoppers, pipes, or similar. Items with an [EMC Lock](https://github.com/DonovanDMC/ProjectExpansion/wiki/EMC-Lock) are refused.

<img alt="A chest and hopper feeding items into an EMC Link" src="images/EMC-Link/importing-items.png" width="400" />
<hr>

## Exporting Items
To export items, it's a bit more complicated.

### Setting The Export Item
To set the export item, click on the block with the item. This item must have an emc value. Any NBT values will be striped off. See [NBT Filtering](#nbt-filtering) for more info.

<img alt="Setting an EMC Link's export item: &quot;Export item has been set to Stone&quot;" src="images/EMC-Link/setting-export-item.png" width="75%" />

### Fluids
Setting the exported fluid is done via setting the export item as a bucket of whatever fluid you want to export. If the fluid does not have a bucket, or the bucket does not have an emc value, it cannot be used.
<details>
<summary>Technical Info</summary>
Technically, the item doesn't need to be a "bucket" per se, it just needs to extend the <code>BucketItem</code> class.
</details>

### Retrieving The Export Item
To retrieve an item, right click on the block with an empty hand. You must have the emc value of the item to retrieve any items.

<img alt="Taking stone out of an EMC Link with an empty hand" src="images/EMC-Link/taking-export-item.png" width="45%" />&nbsp;<img alt="Trying to take an item without enough EMC: &quot;You do not have enough emc to purchase this&quot;" src="images/EMC-Link/not-enough-emc.png" width="45%" />

Extracting items can also be automated with hoppers, pipes, or similar. The cost of exporting fluids is calculated by dividing the bucket cost by 1000, then multiplying back up to whatever amount is being exported. This does mean that it's slightly more expensive than exporting a bucket itself would be.

<img alt="A hopper pulling items out of an EMC Link into a chest" src="images/EMC-Link/extracting-items.png" width="400" />&nbsp;<img alt="An EMC Link set to a water bucket, with a pipe filling a tank from it" src="images/EMC-Link/exporting-fluid.png" width="400" />

### Clearing The Export Item
To clear the export item, right click while crouching. The current export item must be cleared before setting a new one.

<img alt="Clearing an EMC Link's export item: &quot;Export item has been cleared.&quot;" src="images/EMC-Link/clearing-export-item.png" width="75%" />
<hr>

## NBT Filtering
By default, all emc links will ignore items if they have any nbt values (enchantments, damage, etc). This filtering can be turned off by shift right clicking on the block with a Philosopher's Stone. The block will have a yellow band around it when filtering is disabled. Shift right click again to toggle the filter back on.

<img alt="An EMC Link with its NBT filter disabled by a philosopher's stone, shown by a yellow band" src="images/EMC-Link/nbt-filter-disabled.png" width="45%" />&nbsp;<img alt="An EMC Link with its NBT filter enabled again" src="images/EMC-Link/nbt-filter-enabled.png" width="45%" />
<hr>

## Advancements
<img alt="EMC Link Advancements" src="images/EMC-Link/advancements.png" width="320" />

## Crafting
Each different tier has a different limitation for emc/items. Apart from the first and last ones, the recipe for each is the previous tier + the [matter](https://github.com/DonovanDMC/ProjectExpansion/wiki/Matter-&-Fuel#matter) of the next tier, and the last one substitutes any [matter](https://github.com/DonovanDMC/ProjectExpansion/wiki/Matter-&-Fuel#matter) for a [final star shard](https://github.com/DonovanDMC/ProjectExpansion/wiki/Stars#final-star-shard).

<img alt="Basic EMC Link recipe, made with covalence dust and a condenser" src="images/EMC-Link/basic-recipe.png" width="244" />&nbsp;<img alt="Upgrading an EMC Link to the next tier with dark matter" src="images/EMC-Link/upgrade-recipe.png" width="244" />&nbsp;<img alt="Upgrading to the final EMC Link with final star shards" src="images/EMC-Link/final-recipe.png" width="244" />
