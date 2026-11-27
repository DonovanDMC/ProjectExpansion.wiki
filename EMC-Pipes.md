EMC Pipes move emc between anything that stores it, like [collectors](https://github.com/DonovanDMC/ProjectExpansion/wiki/Collectors), [relays](https://github.com/DonovanDMC/ProjectExpansion/wiki/Relays), [EMC Storage](https://github.com/DonovanDMC/ProjectExpansion/wiki/EMC-Storage), [power flowers](https://github.com/DonovanDMC/ProjectExpansion/wiki/Power-Flowers), condensers, [EMC Links](https://github.com/DonovanDMC/ProjectExpansion/wiki/EMC-Link) and the [EMC Refinery](https://github.com/DonovanDMC/ProjectExpansion/wiki/EMC-Refinery).
<img width="1870" height="1022" alt="2026-11-26_20 23 06" src="https://github.com/user-attachments/assets/8c854a11-da42-4b2e-8ca7-b015b5175a6b" width="75%">
<hr>

## Connecting
Pipes connect to each other and to anything next to them that stores emc, but nothing moves until a side is set to extract.

* Use a [wrench](#wrench) on a pipe's side to make it extract from the block it's facing. Use it again to go back to a normal side.
* Sneak and use a wrench on a side to disconnect it, and again to connect it back up.

An extracting side pulls emc out of the block it faces and hands it to everything else connected to the pipes. Blocks that push emc out on their own, like collectors and relays, can also push straight into an extracting side, the same as with Pipez's energy pipes.

<img width="1870" height="1022" alt="2026-11-26_20 25 50" src="https://github.com/user-attachments/assets/b3f6037b-865e-4816-88e4-865ad1903388" width="75%">

Extracting sides only give, so a block next to one is never sent emc through it. EMC Links only ever take emc in, so they can't be extracted from.
<hr>

## Settings
Use an extracting side (with anything but a wrench) to open its settings. Each extracting side has its own settings and its own upgrade slot.

<img width="532" height="219" alt="Screenshot_20261126_202651" src="https://github.com/user-attachments/assets/508569c7-68cd-4de4-a9f5-44cf49cf85c2" width="75%">

* **Rate**: how much emc the side can move each tick, which comes from its upgrade.
* **Redstone**: ignored, on when powered, off when powered, or always off. Needs at least a basic upgrade.
* **Distribution**: where the emc goes first. Nearest, furthest, random, or round robin (shared out evenly). Needs at least an improved upgrade.

| Upgrade | EMC per tick |
|---|---|
| None | 16 |
| Basic | 1,024 |
| Improved | 65,536 |
| Advanced | 4,194,304 |
| Ultimate | 268,435,456 |
| Infinity | Unlimited |

The rates can be changed in the server config (`emcPipeRate`, `emcPipeRateBasic` and so on). Pipez's upgrades work in their place.
<hr>

## Crafting
### EMC Pipe
Makes 8, from 6 glass, 2 [Ianthium ingots](https://github.com/DonovanDMC/ProjectExpansion/wiki/Ianthium) and a ProjectE relay mk1.

<img width="378" height="186" alt="2026-11-26_20 28 05" src="https://github.com/user-attachments/assets/2dbe0397-08da-4c6d-a971-9c4860d23d88" width="75%">

### Upgrades
Each upgrade takes the one before it (an EMC Pipe for the basic upgrade), 4 Ianthium ingots and 4 of that tier's [matter](https://github.com/DonovanDMC/ProjectExpansion/wiki/Matter-&-Fuel#matter): dark matter, red matter, magenta matter, blue matter, then [final star shards](https://github.com/DonovanDMC/ProjectExpansion/wiki/Stars#final-star-shard) for infinity.

<img width="378" height="186" alt="2026-11-26_20 28 30" src="https://github.com/user-attachments/assets/665c3f9a-865b-4d89-aef4-25aca9165bf4" width="75%">

### Wrench
Made from 4 Ianthium ingots. Wrenches from other mods work on pipes too.

<img width="405" height="200" alt="Screenshot_20261126_203115" src="https://github.com/user-attachments/assets/14d8d475-617c-4405-ada3-8454a1c47d1e" width="75%">

<!-- SCREENSHOT FOOTER: <sub>Screenshots and testing were done in MINECRAFT_VERSION with [MOD_VERSION](https://github.com/DonovanDMC/ProjectExpansion/releases/tag/MINECRAFT_VERSION-MOD_VERSION).</sub> -->
