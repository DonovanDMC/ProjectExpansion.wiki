A very useful block. These can be used to import both emc & items, and export items & fluids.

<img src="https://user-images.githubusercontent.com/17226394/166133017-e551a816-ee8b-46e4-916b-0d8c2dd6c84d.png" width="75%">
<hr>

## Importing EMC

To import emc, simply place a block that generates emc nearby, or connect an [EMC Pipe](https://github.com/DonovanDMC/ProjectExpansion/wiki/EMC-Pipes). All 6 sides work. (shown: [Collectors](https://github.com/DonovanDMC/ProjectExpansion/wiki/Collectors))

EMC Links only take emc in, it goes straight to the owner, so pipes can't extract from them.

<img src="https://user-images.githubusercontent.com/17226394/166133106-32d3a0e9-55c8-41bc-9030-dd784f41374c.png" width="75%">
<hr>

## Importing Items
To import items, simply push the items into the block via hoppers, pipes, or similar. Items with an [EMC Lock](https://github.com/DonovanDMC/ProjectExpansion/wiki/EMC-Lock) are refused.

<img src="https://user-images.githubusercontent.com/17226394/166133122-7412494e-8f40-4527-86f8-57d6dbbff0f1.png" width="75%">
<hr>

## Exporting Items
To export items, it's a bit more complicated.

### Setting The Export Item
To set the export item, click on the block with the item. This item must have an emc value. Any NBT values will be striped off. See [NBT Filtering](#nbt-filtering) for more info.

<img src="https://user-images.githubusercontent.com/17226394/172098796-4740998d-c096-483b-81fc-bcbacac1a3ff.png" width="75%">

### Fluids
Setting the exported fluid is done via setting the export item as a bucket of whatever fluid you want to export. If the fluid does not have a bucket, or the bucket does not have an emc value, it cannot be used.
<details>
<summary>Technical Info</summary>
Technically, the item doesn't need to be a "bucket" per se, it just needs to extend the <code>BucketItem</code> class.
</details>

### Retrieving The Export Item
To retrieve an item, right click on the block with an empty hand. You must have the emc value of the item to retrieve any items.

<img src="https://user-images.githubusercontent.com/17226394/172098818-abebf5c5-951d-4c33-9d36-21ac1bb96862.png" width="49.4%">&nbsp;<img src="https://user-images.githubusercontent.com/17226394/172098823-670a9a6c-ca5e-41dc-8f4a-ff68dfebc22f.png" width="49.4%">

Extracting items can also be automated with hoppers, pipes, or similar. The cost of exporting fluids is calculated by dividing the bucket cost by 1000, then multiplying back up to whatever amount is being exported. This does mean that it's slightly more expensive than exporting a bucket itself would be.

<img src="https://user-images.githubusercontent.com/17226394/166133392-fe5f4b92-7315-4cc7-a85e-bad4e49d7fa6.png" width="49.4%">&nbsp;<img src="https://user-images.githubusercontent.com/17226394/172104569-38d36095-0cc2-4cd6-a91f-ff45a4aae84f.png" width="49.4%">

### Clearing The Export Item
To clear the export item, right click while crouching. The current export item must be cleared before setting a new one.
<img src="https://user-images.githubusercontent.com/17226394/172098893-0bc6fdec-669c-4064-a4e1-7ef59161b513.png" width="75%">
<hr>

## NBT Filtering
By default, all emc links will ignore items if they have any nbt values (enchantments, damage, etc). This filtering can be turned off by shift right clicking on the block with a Philosopher's Stone. The block will have a yellow band around it when filtering is disabled. Shift right click again to toggle the filter back on.

<img src="https://user-images.githubusercontent.com/17226394/172099565-aa54cd4b-58a4-4ec0-a405-dd614df9ae5b.png" width="49.4%">&nbsp;<img src="https://user-images.githubusercontent.com/17226394/172099566-11a15f28-bd46-471c-b43d-f6f021a6197d.png" width="49.4%">
<hr>

## Crafting
Each different tier has a different limitation for emc/items. Apart from the first and last ones, the recipe for each is the previous tier + the [matter](https://github.com/DonovanDMC/ProjectExpansion/wiki/Matter-&-Fuel#matter) of the next tier, and the last one substitutes any [matter](https://github.com/DonovanDMC/ProjectExpansion/wiki/Matter-&-Fuel#matter) for a [final star shard](https://github.com/DonovanDMC/ProjectExpansion/wiki/Stars#final-star-shard).

<img src="https://user-images.githubusercontent.com/17226394/166139093-69eee385-4782-44b4-8fff-db7c20b671a9.png" width="30%">&nbsp;<img src="https://user-images.githubusercontent.com/17226394/166139126-7373a348-a1d6-416e-9dd0-913f07f8cca4.png" width="30%">&nbsp;<img src="https://user-images.githubusercontent.com/17226394/166139160-8e670b8b-2ea1-436d-a39c-5261d54da432.png" width="30%">



<sub>Screenshots and testing were done in 1.16.5 with [1.0.29](https://github.com/DonovanDMC/ProjectExpansion/releases/tag/1.16.5-1.0.29).</sub>