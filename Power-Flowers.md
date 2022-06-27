These passively generate emc, once every second. This can be changed to any amount of ticks between 1 and 200 (20 ticks per second, 20 default). To help combat lag, power flower generation is further bundled up and dispatched to ProjectE in bursts, as having too many active at one time could previously crash the game. This may cause a slight (50-150ms, 1-3 ticks) delay in processing, which will be virtually unnoticeable.
<img src="https://user-images.githubusercontent.com/17226394/166138801-9bb8a9c8-d29e-422e-ab33-2b6a6d4f0195.png" width="75%">
<hr>

## Crafting
Each different tier has a different generation rate. The values are based on "[some factorial shit or something](https://github.com/DonovanDMC/ProjectExpansion/blob/daf0f696f575ff30711baa7ea46e8ccb07c82df8/src/main/java/cool/furry/mc/forge/projectexpansion/util/Matter.java#L97-L105)".

The recipes for power flowers are pretty straight forward. They take an [emc link](https://github.com/DonovanDMC/ProjectExpansion/wiki/EMC-Link), 2 [compressed collectors](https://github.com/DonovanDMC/ProjectExpansion/wiki/Collectors#compressed-collectors) & 6 [relays](https://github.com/DonovanDMC/ProjectExpansion/wiki/Relays) all of the same tier.

<img src="https://user-images.githubusercontent.com/17226394/166138882-16c4b201-3f5b-4d5a-99cb-745eb1597f99.png" width="75%">


<sub>Screenshots and testing were done in 1.16.5 with [1.0.21](https://github.com/DonovanDMC/ProjectExpansion/releases/tag/1.16.5-1.0.21).</sub>
