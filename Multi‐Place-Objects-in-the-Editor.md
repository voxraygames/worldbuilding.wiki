The editor allows you to place multiple objects in a grid, but it is not enabled by default. See [https://github.com/aardappel/matvoxels/issues/159#issue-1819024926](this github issue) for some reasons why.

To enable it, you need to do the following:

1. Set the key-binding in the settings. In this example, I'm using "left shift".

![lobster_matvoxels_m6mOSZQX9E](https://github.com/aardappel/matvoxels/assets/1245315/ddce3608-eade-4fca-9953-33728ecafa06)

Other key names can be found here: <https://github.com/aardappel/matvoxels/blob/349a7675dbe68f9e90bf0225e118eb19e6e614bd/src/userkey.lobster#L94-L102>

2. Enable the multi-place option in the editor

![lobster_matvoxels_ULrw3LEZDJ](https://github.com/aardappel/matvoxels/assets/1245315/3797b398-30da-4e2a-a92a-1ce2888acdbc)

3. (Optional) Configure the multi-place merge volume size.

If the value is set to 1, then placing a grid of 1x1x1 objects (i.e. objects with a volume of 1) will automatically get merged into a brush, and will not be placed as individual objects in the world. But placing a grid of 1x1x2 objects (i.e. objects with a volume of 2) will not be merged into a brush, and will place each object individually.

4. Choose an object, hold "left shift" and drag to create a grid of those objects.

![lobster_matvoxels_cBgKvQPd7I](https://github.com/aardappel/matvoxels/assets/1245315/c2e5c95f-427c-4445-a3cc-107e4e2cbffc)

5. This will create a box in 3D, so if you want it to be flat on the ground, or vertical like a wall, you can use the "left ctrl" button to lock placement to a plane.

![lobster_matvoxels_GJmQ7xV2lY](https://github.com/aardappel/matvoxels/assets/1245315/d0feed91-93ca-469a-8daf-cdc97980d303)
