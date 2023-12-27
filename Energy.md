# Energy
Nearly every obtainable item has an energy value. Some items are worth more, and some are worth less. For example, diamonds have an energy value of 8192, and cobblestone has an energy value of 1. This means that to create a diamond, you would need 8192 cobblestone (and you can use 1 diamond to create 8192 cobblestone). Items can be converted to the equivalent amount of energy, and vice versa.

Energy can be stored with the player (referred to as "personal energy") by putting items into a [Transmutation Table(t)](Transmutation-Table) or a [Deconstructor](Deconstructor) without an orb inside. Your personal energy is displayed in the bottom right corner of the screen (to avoid interfering with the debug text and MineClone's effects). Personal energy is used for Dark/Red Matter tool abilities and the [Transmutation Table(t)](Transmutation-Table). Due to technical limitations (and me being too lazy to create a complicated solution), personal energy is limited at 2,147,483,647 (which should probably be enough for anyone)
Energy can be stored with the player (referred to as "personal energy") by putting items into a [Transmutation Table(t)](Transmutation-Table) or [Deconstructor](Deconstructor). Your personal energy is displayed in the bottom right corner of the screen (to avoid interfering with the debug text and MineClone's effects). Personal energy is used for Dark/Red Matter tool abilities and the [Transmutation Table(t)](Transmutation-Table). There is a limit to the amount of personal energy a player can have, but since it's in the trillions... it's not really that important. The limit used to be 2,147,483,647, AKA the 32-bit integer limit, but I figured out a way to increase it.

Energy can also be stored inside [Exchange Orbs](Exchange-Orb), either by charging them in the [Transmutation Table(t)](Transmutation-Table), using a [Deconstructor](Deconstructor), or by putting an Orb into an [Energy Collector](Energy-Collectors). [Exchange Orbs](Exchange-Orb) have a maximum energy capacity of 51,200,000 (to match the Klein Star Omegas from Equivalent Exchange).

All base energy values can be found in `zzzz_exchangeclone_init/base_energy_values.lua` (formerly `energy.lua`). Items that can be crafted from those items automatically have their energy values registered. This includes cooking in a furnace, and EVENTUALLY (but not yet) most Technic recipe types (everything that only outputs one type of item). Something needs to be changed in Technic before that's possible.

Surprisingly, the automatic energy values don't really take that long to calculate. The log below is the result of loading ExchangeClone in Mineclone2 (along with a couple of other mods because I was too lazy to disable them). As you can see, it only took about 3 seconds (at least on my computer) to register everything. Of course, adding more mods and other stuff will make it slower.
```
2023-12-26 17:08:02: ACTION[Main]: [ExchangeClone] Registering own stuff
2023-12-26 17:08:02: ACTION[Main]: [ExchangeClone] Done (34.61 milliseconds)
2023-12-26 17:08:05: ACTION[Main]: [ExchangeClone] Registering energy values
2023-12-26 17:08:05: ACTION[Main]: [ExchangeClone]      Iteration #1
2023-12-26 17:08:07: ACTION[Main]: [ExchangeClone]      Iteration #2
2023-12-26 17:08:07: ACTION[Main]: [ExchangeClone]      Iteration #3
2023-12-26 17:08:08: ACTION[Main]: [ExchangeClone]      Iteration #4
2023-12-26 17:08:08: ACTION[Main]: [ExchangeClone]      Iteration #5
2023-12-26 17:08:08: ACTION[Main]: [ExchangeClone]      Iteration #6
2023-12-26 17:08:08: ACTION[Main]: [ExchangeClone]      Iteration #7
2023-12-26 17:08:08: ACTION[Main]: [ExchangeClone]      Iteration #8
2023-12-26 17:08:08: ACTION[Main]: [ExchangeClone]      No change, stopping.
2023-12-26 17:08:08: ACTION[Main]: [ExchangeClone] Done registering energy values (3.051089 seconds)
```