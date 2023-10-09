# Energy
Nearly every obtainable item in MineClone2 and Minetest Game has an energy value. Some items are worth more, and some are worth less. For example, diamonds have an energy value of 8192, and cobblestone has an energy value of 1. This means that to create a diamond, you would need 8192 cobblestone (and you can use 1 diamond to create 8192 cobblestone). Items can be converted to the equivalent amount of energy, and vice versa.

Energy can be stored with the player (referred to as "personal energy") by putting items into a [Transmutation Table(t)](Transmutation-Table) or a [Deconstructor](Deconstructor) without an orb inside. Your personal energy is displayed in the bottom right corner of the screen (to avoid interfering with the debug text and MineClone's effects). Personal energy is used for Dark/Red Matter tool abilities and the [Transmutation Table(t)](Transmutation-Table). Due to technical limitations (and me being too lazy to create a complicated solution), personal energy is limited at 2,147,483,647 (which should probably be enough for anyone)

Energy can also be stored inside [Exchange Orbs](Exchange-Orb), either by charging them in the [Transmutation Table(t)](Transmutation-Table), using a [Deconstructor](Deconstructor), or by putting an Orb into an [Energy Collector](Energy-Collectors). [Exchange Orbs](Exchange-Orb) have a maximum energy capacity of 51,200,000 (to match the Klein Star Omegas from Equivalent Exchange).

All energy values can be found in `energy.lua`.

You can add a custom energy value to any item by adding it to `energy.lua` or setting `exchangeclone_custom_energy` in the item/node definition.