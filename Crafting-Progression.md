**NOTE: NOW MORE CLEARLY IN https://miro.com/app/board/uXjVNrfjKm0=/**

This gives an overview of how a player moves thru crafting levels, depending on what the LD makes available to them.

This shows the information from e.g. https://github.com/aardappel/matvoxels/issues/133 and https://github.com/aardappel/matvoxels/issues/137 in a new order.

There is an example level under `dev/craft_progression.world` that allows you to experience this interactively!

This is normally a graph, but here flattened in text going from most basic to most advanced.
Material/resource/item names will be shown in **BOLD** when they're being produced at this stage, and _ITALIC_ when they're an input requirement.

Sources of materials:
- player start loadout
- quests
- chests
- vending machines
- monster drops
- mining with a jackhammer

First, jackhammers. We will support worlds where destroying/mining things is not possible at all, so typically these have to be given to the player at the start of the level or in a quest/chest.

To make the materials available to the player that the jackhammer can mine, you place an item in the world made out of these things, or, failing that, explicit "pile" objects that produce a single resource when mined. Note that for multi-material objects, they can only be mined if the player is able to mine all materials. A higher level jackhammer can still also mine the lower level materials.

All the jackhammer produces are "canonical materials", more complex things like items have to given or crafted.

## Jackhammer1
earth & plants (a spade-like thing?)

**GARBAGE, PAPER, MEAT, PLANT, FOOD, SLIME, OOZE, WOOL, FEATHERS, SEEDS, DIRT, SAND, CLAY, GRAVEL, WATER, ICE**

## Jackhammer2
wood (an axe like thing?)

**WOOD, DARKWOOD, LIGHTWOOD, BARK, RESIN, FABRIC, ROPE**

## Jackhammer3
stone (a simple jackhammer, or pickaxe/hammer thing)

**FLINT, COAL, STONE, BRICK, LEATHER, FUR, BONE, GLASS**

## Jackhammer4
copper and iron (ores) (a better jackhammer)

**IRON, IRONORE, COPPER, COPPERORE, CRYSTAL, PLASTIC, RUBBER, GEARS, SCREWS, SPRINGS**

## Jackhammer5
steel/silver/gold (ores) (the best jackhammer)

**STEEL, SILVER, SILVERORE, GOLD, GOLDORE, GEM, ELECTRONICS, BATTERIES, CHEMICALS, GUNPOWDER**

## Monster drops
The first list are "resources" that can be either used for crafting or quest requirements.
The second list are materials that can directly be used for crafting. Most have low probability of 10-20%
* Pig: **PIGFOOT, PIGSNOUT, PIGTAIL, PIGEAR** --- **LEATHER, MEAT**
* Mech: **MECHBOLT, MECHNUT, MECHLENS** --- **COPPER, IRON, ELECTRONICS, GEARS, SCREWS, SPRINGS, BATTERIES**
* Shroom: **SHROOMCAP, SHROOMSTEAK, SHROOMSPORES** --- **PLANT, FOOD**
* Ooze: **OOZEEYE, OOZEDROP, OOZEDNA** --- **LEATHER, BONE**
* Treant: **TREANTLIMB, TREANTMOSS, TREANTLEAF, TREANTSAP** --- **WOOD, BARK, RESIN**
* Zombie: **ZOMBIESKULL, ZOMBIEBRAIN, ZOMBIEEYE, ZOMBIETOE** --- **LEATHER, BONE**
* Scarecrow:  **SCARECROWPUMPKINRIND, SCARECROWSTRAW, SCARECROWDENIM, SCARECROWPUMPKINSEED** --- **PLANT, FOOD**
* Gillman: **FISHMANFIN, FISHMANEYE, FISHMANFISHOIL** --- **WATER, MEAT**
* Ratman: **RATMANRATTAIL, RATMANCHEESE** --- **LEATHER, FUR**

All: **COIN**

## Player crafting
Player can craft most basic things in their inventory without needing a workbench. They can also craft any item they have previously mined and hold the equivalent resources for.
* **HEALTH**: _PLANT, FABRIC_
* **CHEST**: _WOOD_

## Wood Workbench
Requires _WOOD_ to be crafted (thus _Jackhammer2_ or wood given elsewhere).
* **REDCHEST**: _WOOD_
* **ARMOR1**: _LEATHER, FABRIC_
* **BAG**: _LEATHER, FABRIC_
* **BOOTS**: _LEATHER, FABRIC_

## Stone Workbench
Requires _STONE_ to be crafted (thus _Jackhammer3_ or stone given elsewhere).
* **ARMOR2**: _LEATHER, STONE_
* **ARMOR3**: _LEATHER, COPPER_

## Smelter
Requires _STONE_ to be crafted (thus _Jackhammer3_ or stone given elsewhere).
* **COAL**: _WOOD_
* **COPPER**: _COPPERORE, COAL_
* **IRON**: _IRONORE, COAL_
* **SILVER**: _SILVERORE, COAL_
* **GOLD**: _GOLDORE, COAL_

## Iron Workbench
Requires _IRON_ to be crafted (thus _Jackhammer4_ or iron given elsewhere).
* **ARMOR4**: _LEATHER, IRON_
* **ARMOR5**: _LEATHER, GOLD_
* **MODERNCRATE**: _STEEL, GLASS_
* **METALBARREL**: _IRON_
* **BULLETS**: _GUNPOWDER, PLASTIC_
* **COIN**: _GOLD_

## Cooking station 
Requires _IRON_ to be crafted (thus _Jackhammer4_ or iron given elsewhere).
