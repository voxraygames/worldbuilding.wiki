This page is meant to answer "how to create things in game"

# 1: Building components in MagicaVoxel

* General art parameters are in https://github.com/aardappel/matvoxels/wiki/Art-Style
* Worth reading before saving vox files: https://github.com/aardappel/matvoxels/wiki/Materials-for-gameplay
* Other art related docs: https://github.com/aardappel/matvoxels/wiki/Trees

The general idea is that you make all unique bits of geometry in MV as models of a multiple of 9 in each dimension. Think of this of making a "kit" of things to build the actual in-game object from, though in some cases (especially for smaller things) you simply model the entire thing in MV.

Save under `mats`. Try and pick a good spot and name that you don't have to change later, since model and world files refer to these filenames, so renaming them later would break things unless special action is taken.

# 2: Bringing things into the engine.

- In-game, press `ESC` to get to the menus.
- Under `World`, you may want to turn off `World sim / monsters`, this will stop them from wandering onto the things you're building :)
- Open up the `Editor` item. While this is open you are in an editor mode that makes more operations available for placing items than normal.
- Under `Editor`, `Load Voxels` allows you to load any voxel model and it a copy of this voxel model is now at the *end* of your inventory.
  - The hotbar on the left only shows the first 10 elements or so, so you may have to scroll down (mousewheel) to find it.
  - Alternatively, there is also an `Inventory` in the menus where you can see the full list, and can move items up and down for quicker access, delete 
    items etc.
- You can now place it directly in the world, but the real fun is to create a "platform" (orange model):
   - Make sure you have the editor open, then drag that out on the landscape to create a larger platform.
   - Now place any models on top of the platform to create a large whole (a "model" or "prefab")
   - When done, hold `ALT` and click on the platform, a copy of the model ends up in your inventory like before.
   - Like this, you can build a library of world objects.
- Models will be part of the world when placed, and/or can be kept in the inventory, and all will be saved when
  you used the "Save" functionality under "World".
  - To store a model for use in another world, you can also save it to file `Editor -> Save Brush` (a name is generated 
    automatically) and similarly load them back in with `Load Brush`. Also feel free to rename it and add it to the repo (in a subdir under brush probably) if you want to keep it around for longer. These files refer to .vox files by name, so if you rename those, things may no longer work.

# 3: World building.

Once you have a good collection of models/brushes to build with, there are some tools to create worlds with beyond just placing brushes.

First, the engine can create a random starter world for you to build on. Under "World", "New World" there are all the parameters. It has the option to place all sorts of stuff randomly, but you may want to turn most of these off (at `0`), except maybe for paths or trees. You can always delete what it creates later, but if that is too much work, better just disable or reduce it here. Run "Generate" a few times until you have a landscape configuration that looks interesting to you, and/or supports the kind or architecture/gameplay you want to build.

Then, "Editor" has a couple of operations you can select from (using keyboard shortcuts if you want):

* Attach: this is the default, to place models/brushes from the inventory. While in this mode it should show a preview of where your brush will be placed, press "/" to rotate the brush before placing.
* Erase: erases whole objects at once, careful! Useful to shape the randomly generated world to be more the way you want.
* Copy: copies currently highlighted brush to inventory, doesn't change anything. Useful to quickly get a brush you've already used, as opposed to loading it from disk.
* Paint (only works on 1x1x1 blocks): change an existing block to a new one, kind of like erase+attach in one go.

As you see there is currently no "Move" operation, you'd instead do Erase then Attach.

The above operations are typically applied with a left-mouse click, but you can also left-mouse drag to do a "box" operation with some of the above. This typically only works if your currently selected brush is 1x1x1 in size. You can use this to create whole floors/walls from a small brush, or use "Erase" to cut holes, or "Paint" to change the block type, almost like a voxel editor. Since this generates a large amounts of small objects, this is typically not intended for world editing, but typically should only be used when building a larger brush on a platform, see (2) above.

Make sure to use "Save World" frequently :) There is no undo as of this writing.

