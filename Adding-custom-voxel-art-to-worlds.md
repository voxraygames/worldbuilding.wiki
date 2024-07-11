The folder `mats/user` has a special purpose: to include user-made `.vox` files into `.world` files automatically.

This makes it easier for anyone to make worlds with custom voxel art.

To do this:
- Make a directory under mats/user with whatever username or online handle you wish.
  Make sure it is very unique, so it is unlikely to clash with any other users.
- Stick `.vox` that you wish to use in your world in this user directory.
  For example, `mats/user/voxelmaster99/mybrick.vox`
  Use MagicaVoxel to created/edit these.
  Any `.json` with the same name will be picked up as well.
- From the in-game editor, use these voxel files as you wish.
- When a world is saved, it will automatically include these voxel files in the `.world` file,
  so the world will load correctly for anyone that does not have these voxel files.
  This as opposed to voxel files in the other directories which are a fixed part of the game
  and are NOT included in the .world file (merely referred to by name).
- When a world is loaded, if voxel files it needs exist in `mats/user`, it will prefer these over
  similarly named files inside the `.world` file, allowing you to keep updating them easily
  as needed.

Using user voxel files this way does make world files larger, so if it is possible to use
existing voxel art in the game, or contribute new voxel art to the game permanently, that is
still preferrable over using this directory.