## Command List
We have several commands to help with managing player emc and knowledge. Every command is under `/projectexpansion`, which can be shortened to `/pex` or `/px`.


## EMC
<img src="https://github.com/DonovanDMC/ProjectExpansion/assets/17226394/ba82fdaa-6762-4d6d-a330-4f1667c4b3ee" width="50%">

If a player's emc is modified by another player, console, or command blocks, a notification will be sent if not disabled in the config.

<img src="https://user-images.githubusercontent.com/17226394/172101466-03f711fb-ef4d-4bb6-bd08-0148bc95dfe4.png" width="75%">

### Add EMC
This will add the given value to the player's emc.

<img src="https://github.com/DonovanDMC/ProjectExpansion/assets/17226394/288c4431-a628-4300-a2a4-2c6b92eda1ca" width="75%">

### Get EMC
This will show the player's emc.

<img src="https://github.com/DonovanDMC/ProjectExpansion/assets/17226394/7f7f9cb0-1d9c-4fb0-bd05-4eeb23303247" width="75%">

### Remove EMC
This will remove the given value from the player's emc.

<img src="https://github.com/DonovanDMC/ProjectExpansion/assets/17226394/fffca017-2724-4484-9023-2e34d870aa49" width="75%">

### Set EMC
This will set their emc to the provided value.

<img src="https://github.com/DonovanDMC/ProjectExpansion/assets/17226394/4bb1f039-a097-4209-bcca-9775fac040a1" width="75%">

### Test EMC
This will test if the provided value could be removed from emc. This can be used for command blocks/secoreboards and things.

<img src="https://github.com/DonovanDMC/ProjectExpansion/assets/17226394/5ed3ab84-48cf-44bf-987c-4d94ce0137d4" width="49.4%">&nbsp;<img src="https://github.com/DonovanDMC/ProjectExpansion/assets/17226394/0270262a-3413-4a5b-86d5-12265c0bdcc0" width="49.4%">

## Knowledge `
<img src="https://github.com/DonovanDMC/ProjectExpansion/assets/17226394/d925c038-c3ca-48e5-83a5-d2c5166356a0" width="50%">

If a player's knowledge is modified by another player, console, or command blocks, a notification will be sent if not disabled in the config.

<img src="https://user-images.githubusercontent.com/17226394/172101466-03f711fb-ef4d-4bb6-bd08-0148bc95dfe4.png" width="75%">

### Clear Knowledge
This will remove all of the player's knowledge entries.

<img src="https://github.com/DonovanDMC/ProjectExpansion/assets/17226394/92825ecf-a7dd-47ee-bf6c-4a3427d8082c" width="75%">

### Learn Knowledge
Any item with an emc value can be added to a player's knowledge via this.

<img src="https://github.com/DonovanDMC/ProjectExpansion/assets/17226394/c74ed1b2-7c9b-4fb0-a512-64f5cc63a5e2" width="75%">

### Test Knowledge
This will test if the player has the provided item learned. This can be used for command blocks/secoreboards and things.

<img src="https://github.com/DonovanDMC/ProjectExpansion/assets/17226394/7e592171-dfca-4b0c-856c-9794b96a5bb0" width="49.4%">&nbsp;<img src="https://github.com/DonovanDMC/ProjectExpansion/assets/17226394/9133eee2-5cde-407e-a2a7-97b264e7ef40" width="49.4%">

### Unlearn Knowledge
Any knowledge can be removed with this.

<img src="https://github.com/DonovanDMC/ProjectExpansion/assets/17226394/d5fe497e-dedf-40b6-a873-6127e499ac5f" width="75%">

## Book

<img src="https://github.com/DonovanDMC/ProjectExpansion/assets/17226394/ef087a05-f645-4bb8-82e0-d9e304959689" width="75%">

These commands can be used to manage held [Alchemical Books](https://github.com/DonovanDMC/ProjectExpansion/wiki/Alchemical-Book), or player's Alchemical Book locations. Each command accepts a `hand`, or `player` argument.

If a player's book is modified by another player, console, or command blocks, a notification will be sent if not disabled in the config.

<img src="https://github.com/DonovanDMC/ProjectExpansion/assets/17226394/662cfba5-1fdb-4880-b01a-d1c0297de97a" width="75%">

### Add Location

A location can be added to any player, or a held book via coordinates, dimension, and a provided name.

<img src="https://github.com/DonovanDMC/ProjectExpansion/assets/17226394/c67c593f-0d12-442b-bcca-c4457dadcfb9" width="75%">

### Clear Locations

Removes all locations present in a book or player.

<img src="https://github.com/DonovanDMC/ProjectExpansion/assets/17226394/5daedb18-ca48-4b6a-b757-fb8de9e6e87f" width="75%">

### Dump Locations

Outputs the locations contained in a book or player in a format that can be provided to a developer. Click the text to copy it.

<img src="https://github.com/DonovanDMC/ProjectExpansion/assets/17226394/5823d5a1-6249-440a-b048-7733959b0a9b" width="75%">

### List Locations

Outputs a list of the locations contained in a book or player. Click on the coordinates and dimension (if not in the same dimension) to go there.

<img src="https://github.com/DonovanDMC/ProjectExpansion/assets/17226394/e7ad70be-f37d-4b6c-a158-fdc295dcbbcf" width="75%">

### Remove Location

Removes a location by name from a book or player. The location will be output in a format similar to the list command, just in case removal was accidental.

<img src="https://github.com/DonovanDMC/ProjectExpansion/assets/17226394/64e79d2b-d2c7-47a0-9a92-e9846ec035e4" width="75%">

### Reindex Locations

Renumbers the locations in a book or player so they're in order with no gaps, without changing their names or positions.

<img width="907" height="183" alt="Screenshot_20261126_205847" src="https://github.com/user-attachments/assets/a1a17324-68e1-466f-b1a0-c63501455c3e" width="75%">

<sub>Screenshots and testing were done in 1.19.2 with [1.0.10](https://github.com/DonovanDMC/ProjectExpansion/releases/tag/1.19.2-1.0.10).</sub>

## Other Commands

### Reload EMC
`/pex reloademc` reloads every emc value without restarting, like after changing ProjectE's custom emc values. This is experimental, and can be turned off with the `enableReloadEMCCommand` server config option. Requires op.

<img width="1012" height="289" alt="Screenshot_20261126_205944" src="https://github.com/user-attachments/assets/cbaa767f-6288-48cc-813f-238b52fa4b30" width="75%">

ProjectE's `/projecte setemc`, `removeemc` and `resetemc` normally need a restart or this command to apply. Turning on the `reloadEMCAfterCommands` server config option reloads right after them instead.

### Set Owner
`/pex setowner <pos> <player>` changes who owns a block, like an [EMC Link](https://github.com/DonovanDMC/ProjectExpansion/wiki/EMC-Link) or [power flower](https://github.com/DonovanDMC/ProjectExpansion/wiki/Power-Flowers). Requires op.

<img width="1080" height="656" alt="Screenshot_20261126_210040" src="https://github.com/user-attachments/assets/9141f989-196b-4914-80c6-ba3a7a96cb1a" width="75%">

### Dump Fuel Map
`/pex dumpfuelmap` lists every fuel in ProjectE's fuel chain, with its emc and how much more each step costs.

<img width="1006" height="686" alt="Screenshot_20261126_210206" src="https://github.com/user-attachments/assets/c665a9c5-8f8a-4106-8e29-160e42bc87e7" width="75%">

### EMC Display
`/pex emcdisplay` opens the editor for moving the [emc display](https://github.com/DonovanDMC/ProjectExpansion/wiki/EMC-Display).

### Wiki
`/pex wiki` links this wiki.

<!-- SCREENSHOT FOOTER: a line for the screenshots of the Other Commands section, like <sub>Screenshots and testing were done in MINECRAFT_VERSION with [MOD_VERSION](https://github.com/DonovanDMC/ProjectExpansion/releases/tag/MINECRAFT_VERSION-MOD_VERSION).</sub> -->
