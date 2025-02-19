It is important that we build up a correct set of materials for all world objects for crafting and destruction.

We can now assign materials even after the fact, and for sub models in multi_ files, see https://github.com/aardappel/matvoxels/wiki/Model-Metadata, so it is important we have the right ones available!

To create more materials, all that needs to be done is to add them to the `canonical` and `canonical_damaged` folders, and the game will know about them.

Before thinking to add them, understand that these play a different role than materials in other games. These materials are things you obtain when breaking down a world model, and that same model can also be crafted from, so a wooden door with iron bracing results in wood+iron and can be made from the same. So this list shouldn't contain things like "iron bar" which is not a material, but a model consisting of a material. Thus, to put something on this list, think what models would consist of this.

Some of these arguable could use more variation, e.g. should be have different kinds of wood, gems, etc? Maybe yes, but we should be aware of the gameplay effects: if there's certain things that need `pine_wood` instead of `wood`, can the player obtain this? Are there trees in the world that give this? Is it fun to have to search for specific wood types when crafting wood things? The answer may be yes, but it should be thought about.. we likely will want to create "subclasses" of some materials, but not all. Most less common materials are probably fine having a single generic type. Also think of inventory management, having your inventory cluttered by 10 types of everything does not make for a more fun game. Also, just because we only have 1 crystal material doesn't mean we can't craft different colored materials from it, in the end the visual representation is a property of the model, not the material!

(between parenthesis: the jackhammer level to destroy this material, 1-5, followed by weight)

- Generic:
  - [x] garbage (1, 0.05)
- Metals:
  - [x] iron (4, 0.4)
  - [x] steel (5, 0.5)
  - [x] copper (4, 0.35)
  - [x] silver (5, 0.6)
  - [x] gold (5, 0.8)
- Ores/Raw (made into metals using a smelter?):
  - [x] ironore (4, 0.4)
  - [x] copperore (4, 0.35)
  - [x] silverore (5, 0.6)
  - [x] goldore (5, 0.8)
  - [x] flint (3, 0.2)
  - [x] coal (3, 0.2)
  - [x] crystal (4, 0.15)
  - [x] gem (5, 0.25)
- Woods:
  - [x] wood (2, 0.15)
  - [x] darkwood (2, 0.2)
  - [x] lightwood (2, 0.1)
  - [x] paper (1, 0.02)
  - [x] bark (2, 0.1)
  - [x] resin (2, 0.1)
- Stones:
  - [x] stone (3, 0.3)
  - [x] brick (3, 0.3)
- Organic:
  - [x] meat (1, 0.1)
  - [x] plant (1, 0.03)
  - [x] vegetables (1, 0.05) (used to be "food")
  - [x] oil (1, 0.05) (used to be "slime")
  - [x] ooze (1, 0.05)
  - [x] leather (3, 0.1)
  - [x] fur (3, 0.1)
  - [x] fabric (2, 0.05)
  - [x] wool (1, 0.02)
  - [x] bone (3, 0.2)
  - [x] feathers (1, 0.01)
  - [x] rope (2, 0.05)
  - [x] seeds (1, 0.01)
- Earth:
  - [x] dirt (1, 0.1)
  - [x] sand (1, 0.1)
  - [x] clay (1, 0.15)
  - [x] gravel (1, 0.2)
- Glass: 
  - [x] glass (2, 0.1)  (this used to be 3, but since its so easy to break, 2 seems like it fits better)
- Liquids
  - [x] water (1, 0.1)
  - [x] ice (1, 0.1)
- Advanced:
  - [x] plastic (4, 0.2)
  - [x] rubber (4, 0.2)
  - [x] electronics (5, 0.3)
  - [x] gears (4, 0.4)
  - [x] screws (4, 0.5)
  - [x] springs (4, 0.3)
  - [x] batteries (5, 0.5)
  - [x] chemicals (5, 0.2)
  - [x] gunpowder (5, 0.2)

