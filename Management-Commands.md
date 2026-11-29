## Command List
We have several commands to help with managing player emc and knowledge. Every command is under `/projectexpansion`, which can be shortened to `/pex` or `/px`.


## EMC
<img alt="The /pex emc subcommands: add, get, remove, set and test" src="images/Management-Commands/emc-subcommands.png" width="50%" />

If a player's emc is modified by another player, console, or command blocks, a notification will be sent if not disabled in the config.

<img alt="The notification a player gets when their EMC is changed by someone else" src="images/Management-Commands/change-notification.png" width="75%" />

### Add EMC
This will add the given value to the player's emc.

<img alt="/pex emc add, adding 50 EMC" src="images/Management-Commands/emc-add.png" width="75%" />

### Get EMC
This will show the player's emc.

<img alt="/pex emc get, showing &quot;You have 50 emc&quot;" src="images/Management-Commands/emc-get.png" width="75%" />

### Remove EMC
This will remove the given value from the player's emc.

<img alt="/pex emc remove, removing 25 EMC" src="images/Management-Commands/emc-remove.png" width="75%" />

### Set EMC
This will set their emc to the provided value.

<img alt="/pex emc set, setting the EMC to 75" src="images/Management-Commands/emc-set.png" width="75%" />

### Test EMC
This will test if the provided value could be removed from emc. This can be used for command blocks/secoreboards and things.

<img alt="/pex emc test passing: &quot;You do have enough emc to remove 50.&quot;" src="images/Management-Commands/emc-test-pass.png" width="45%" />&nbsp;<img alt="/pex emc test failing: &quot;You do not have enough emc to remove 100&quot;" src="images/Management-Commands/emc-test-fail.png" width="45%" />

## Knowledge `
<img alt="The /pex knowledge subcommands: clear, learn, recheckadvancements, test and unlearn" src="images/Management-Commands/knowledge-subcommands.png" width="50%" />

If a player's knowledge is modified by another player, console, or command blocks, a notification will be sent if not disabled in the config.

<img alt="The notification a player gets when their EMC is changed by someone else" src="images/Management-Commands/change-notification.png" width="75%" />

### Clear Knowledge
This will remove all of the player's knowledge entries.

<img alt="/pex knowledge clear: &quot;Successfully cleared your knowledge&quot;" src="images/Management-Commands/knowledge-clear.png" width="75%" />

### Learn Knowledge
Any item with an emc value can be added to a player's knowledge via this.

<img alt="/pex knowledge learn, learning stone" src="images/Management-Commands/knowledge-learn.png" width="75%" />

### Recheck Advancements
`/pex knowledge recheckadvancements [player]` gives any advancements for having an item that the player has learned, like items crafted in the [Arcane Transmutation Tablet](https://github.com/DonovanDMC/ProjectExpansion/wiki/Arcane-Transmutation-Tablet), which didn't count before. Without a player it rechecks your own. Requires op.

<img alt="/pex knowledge recheckadvancements: &quot;Rechecked 3 learned items, which completed 2 advancements.&quot;" src="images/Management-Commands/knowledge-recheck-advancements.png" width="75%" />

### Test Knowledge
This will test if the player has the provided item learned. This can be used for command blocks/secoreboards and things.

<img alt="/pex knowledge test passing: &quot;You do have knowledge of [Stone]&quot;" src="images/Management-Commands/knowledge-test-pass.png" width="45%" />&nbsp;<img alt="/pex knowledge test failing: &quot;You do not have knowledge of [Oak Planks]&quot;" src="images/Management-Commands/knowledge-test-fail.png" width="45%" />

### Unlearn Knowledge
Any knowledge can be removed with this.

<img alt="/pex knowledge unlearn, unlearning stone" src="images/Management-Commands/knowledge-unlearn.png" width="75%" />

## Book

<img alt="The /pex book subcommands: add, clear, dump, list, reindex and remove" src="images/Management-Commands/book-subcommands.png" width="75%" />

These commands can be used to manage held [Alchemical Books](https://github.com/DonovanDMC/ProjectExpansion/wiki/Alchemical-Book), or player's Alchemical Book locations. Each command accepts a `hand`, or `player` argument.

If a player's book is modified by another player, console, or command blocks, a notification will be sent if not disabled in the config.

<img alt="The notification a player gets when their locations are changed by someone else" src="images/Management-Commands/book-notification.png" width="75%" />

### Add Location

A location can be added to any player, or a held book via coordinates, dimension, and a provided name.

<img alt="/pex book add, adding a location named test" src="images/Management-Commands/book-add.png" width="75%" />

### Clear Locations

Removes all locations present in a book or player.

<img alt="/pex book clear: &quot;Your locations have been cleared.&quot;" src="images/Management-Commands/book-clear.png" width="75%" />

### Dump Locations

Outputs the locations contained in a book or player in a format that can be provided to a developer. Click the text to copy it.

<img alt="/pex book dump, printing the locations as data" src="images/Management-Commands/book-dump.png" width="75%" />

### List Locations

Outputs a list of the locations contained in a book or player. Click on the coordinates and dimension (if not in the same dimension) to go there.

<img alt="/pex book list, listing a location's name, position and dimension" src="images/Management-Commands/book-list.png" width="75%" />

### Remove Location

Removes a location by name from a book or player. The location will be output in a format similar to the list command, just in case removal was accidental.

<img alt="/pex book remove, removing the location named test" src="images/Management-Commands/book-remove.png" width="75%" />

### Reindex Locations

Renumbers the locations in a book or player so they're in order with no gaps, without changing their names or positions.

<img alt="/pex book reindex: &quot;Your teleport locations have successfully been reindexed.&quot;" src="images/Management-Commands/book-reindex.png" width="75%" />

<sub>Screenshots and testing were done in 1.19.2 with [1.0.10](https://github.com/DonovanDMC/ProjectExpansion/releases/tag/1.19.2-1.0.10).</sub>

## Other Commands

### Reload EMC
`/pex reloademc` reloads every emc value without restarting, like after changing ProjectE's custom emc values. This is experimental, and can be turned off with the `enableReloadEMCCommand` server config option. Requires op.

<img alt="/pex reloademc, with its warning and &quot;Successfully reloaded 1694 emc values&quot;" src="images/Management-Commands/reload-emc.png" width="75%" />

ProjectE's `/projecte setemc`, `removeemc` and `resetemc` normally need a restart or this command to apply. Turning on the `reloadEMCAfterCommands` server config option reloads right after them instead.

### Set Owner
`/pex setowner <pos> <player>` changes who owns a block, like an [EMC Link](https://github.com/DonovanDMC/ProjectExpansion/wiki/EMC-Link) or [power flower](https://github.com/DonovanDMC/ProjectExpansion/wiki/Power-Flowers). Requires op.

<img alt="/pex setowner, setting a power flower's owner: &quot;Successfully set the owner of the block to Dev.&quot;" src="images/Management-Commands/set-owner.png" width="75%" />

### Dump Fuel Map
`/pex dumpfuelmap` lists every fuel in ProjectE's fuel chain, with its emc and how much more each step costs.

<img alt="The /pex dumpfuelmap table, listing each fuel with its EMC and index" src="images/Management-Commands/dump-fuel-map.png" width="75%" />

### EMC Display
`/pex emcdisplay` opens the editor for moving the [emc display](https://github.com/DonovanDMC/ProjectExpansion/wiki/EMC-Display).

### Wiki
`/pex wiki` links this wiki.
