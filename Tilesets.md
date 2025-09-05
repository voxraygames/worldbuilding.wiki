A tileset is a set of 6 (or sometimes 16) voxel models or brushes that the game will automatically place for you fitting to neighboring objects of the same tileset.

For example, here are two tilesets, an orange and a green one:



If this id is the same for adjacent objects in the world, the model for these objects will be chosen and updated to the correct tile of a tileset to make them fit neatly. A tileset consists of 6 possible tiles, whose names should end in the given index:
   * `_0`: none of the surrounding tiles match this one, i.e. a tile that has clearly marked borders/edges on all sides.
   * `_1`: only 1 side is the same, i.e. a peninsula looking tile.
   * `_2`: 2 sides the same, adjacent, i.e. a corner.
   * `_3`: 3 sides the same, i.e. an object on the edge of a larger shape.
   * `_4`: 4 sides the same, i.e. an object in the center.
   * `_5`: 2 sides the same, but on opposite sides, i.e. the middle of a line.

  There are examples of sets of brushes that conform to this pattern in `worlds/dev/landscape3x3.world`