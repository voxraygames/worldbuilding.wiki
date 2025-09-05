A tileset is a set of 6 (or sometimes 16) voxel models or brushes that the game will automatically place for you fitting to neighboring objects of the same tileset.

For example, here are two tilesets, an orange and a green one, made as simple voxel models in MagicaVoxel (you can find these in `mats/base/tilesets/multi_tileset_example.vox`):

<img width="1677" height="871" alt="MagicaVoxel_21rjZXB8rX" src="https://github.com/user-attachments/assets/7903a089-267f-4226-9aa5-a1e204302ed4" />

When using any of these in game in the editor, the game will automatically pick the right model from the set of 6, at the correct rotation, to fit:

<img width="656" height="476" alt="screenshot-2025-09-05-10-52-08" src="https://github.com/user-attachments/assets/fde690f8-ed39-4e45-9dda-4f2986b217b1" />

The best part is that this works even in-game, if a player destroys one of these blocks, the remaining blocks will adapt to the new shape.

Notice that the orange green are separate, which is because they are different tilesets. A tileset is determined by the `tileset` metadata, for example `{ tileset: "my_green_tileset1" }` (for more on model metadata, see [[Model Metadata]]). You want to make sure that all 6 different configurations have the same tileset name. You can see how this is specified for the example tiles above in `mats/base/tilesets/multi_tileset_example.json`.

The names of the models (either the filename, or if all in a single multi .vox file, the names of models in there) should end in the given index (which corresponds to the 6 pictures above):
   * `_0`: none of the surrounding tiles match this one, i.e. a tile that has clearly marked borders/edges on all sides.
   * `_1`: only 1 side is the same, i.e. a peninsula looking tile.
   * `_2`: 2 sides the same, adjacent, i.e. a corner.
   * `_3`: 3 sides the same, i.e. an object on the edge of a larger shape.
   * `_4`: 4 sides the same, i.e. an object in the center.
   * `_5`: 2 sides the same, but on opposite sides, i.e. the middle of a line.

There are examples of sets of brushes that conform to this pattern in `worlds/dev/landscape3x3.world`
