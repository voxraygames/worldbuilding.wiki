NPC heads can be built from components. Each of the components is currently stored in "mats/npcs/heads/multi_npc_heads.vox".

Currently the following components can be customized:

* `head` shape
* `eyebags`
* `eyeliner` (side of eyes)
* `eyeshadow` (above eye)
* `mouth`
* `beard`
* `mustache`
* `earrings`
* `hair`
* `glasses`
* `hat`

## Customizing a head in the editor

![lobster_matvoxels_gNLenCBJNs](https://github.com/user-attachments/assets/c08cd21f-a837-463a-9136-fe208d53c798)

Click the "Customize" button in the NPC property editor, under the "head" tree node. The head may change slightly, since the customization system tries to keep the heads more consistent than the previous system.

![lobster_matvoxels_BlQTchgqsX](https://github.com/user-attachments/assets/4ec902c3-4669-45c9-9a8d-f938f015b5b2)

The palette can be chosen for the following components: `hair`, `eye`, `skin`, `hat`, `earring`, and `glasses`. The skin color and sometimes the hat color will also be used for body parts, for consistency.

![lobster_matvoxels_f6EUq03GVk](https://github.com/user-attachments/assets/a4f3efe5-c6a6-40b6-b450-93e15e908814)

Each component can be chosen from the combo boxes. Only `head` and `hair` are required.

## Creating a new component

![MagicaVoxel_sTsqwWzmrs](https://github.com/user-attachments/assets/74088694-5c3e-442d-b008-d37a1bfd1018)

Each of these components can be added as a submodel in the "multi_npc_heads.vox" file. You must give the submodel a name with the correct prefix, `head_`, `eyebrows_`, etc. See the existing components for some examples. If you've properly named and added a component, it will automatically be found by the editor.

**Make sure you put the new component near the other components of that type, it affects they way MagicaVoxel renders.**

When creating a new component, try to use the smallest size possible that is a multiple of 9 in each dimension, e.g. 18x18x18 or 18x27x18, etc.

Sometimes when adding a component, it will look like it won't render properly in MagicaVoxel -- you'll see z-fighting like this:

![MagicaVoxel_w85XVZ1WA9](https://github.com/user-attachments/assets/bd19b174-fef0-44a8-ae8f-318a4ea8b595)

In that case, try hitting the "Render" mode button in the upper-left. It will give you a better indication whether it will render properly in game.

![MagicaVoxel_YlQC017UxG](https://github.com/user-attachments/assets/5a9ff5f1-5230-4016-8d8a-fd277344e658)

### Choosing colors for a component

![MagicaVoxel_s59N1vGA9q](https://github.com/user-attachments/assets/9e1963d7-934a-4f50-b974-4d912ce226db)

Each component can use any color in the palette, but keep in mind that these palettes can be chosen arbitrarily by the level designer. In general, most components only use only the colors from its specified palette region: `hair`, `eye`, `skin`, `hat`, `earring`, `glasses`.

You can use the "flag" button in the palette view to help you see which colors you are using for your component:

![MagicaVoxel_Z0I2MkAIoM](https://github.com/user-attachments/assets/740549e2-8413-40bd-97b1-9a188edc121e)

It will place a dot over the colors used:

![MagicaVoxel_qNwTBB0ipR](https://github.com/user-attachments/assets/40ff4b53-c7bd-419e-ad80-aa7f647e3780)

If you find that a component is using the wrong palette entry, you can use the paint bucket tool to change all of the colors for that component:

![MagicaVoxel_tqlyCFKiAo](https://github.com/user-attachments/assets/ab55a1a8-a4e0-4a43-87d6-2060d0fa6dc4)

## Creating a new palette

All palette files are in "mats/npcs/heads/palettes". You can create a new one using the same prefix as in MagicaVoxel, e.g. "hair_blonde.pal.vox" or "skin_light_purple.pal.vox".

To make a new palette, it's easiest if you copy one of the existing ones and modify it (or use "Save As" from MagicaVoxel). They are specified as MagicaVoxel files without any models in them. When you've properly added a new palette file, it will automatically show up in the editor.

**Make sure the "Outline" view is empty!**

![MagicaVoxel_WsKMIp6TMa](https://github.com/user-attachments/assets/1ccb4945-4096-4880-8f75-f910939de51d)

Notice that the palette is completely empty except for one region: you should only change these colors! You can use all 16 colors, but make sure that they match the same palette entries as used in the other components. As an example, these are the colors from the "hat_black_red.pal.vox" palette. The black gradient on the left is the primary color of the hat. The red gradient on the right is typically used for an accent color (e.g. a band). The brown color in the middle is another color that is only used for a few hats.

Currently this is a bit haphazard, sorry! We can safely clean it up later, but it will require changing all palettes and all components to match!

![MagicaVoxel_aKEDCqqFls](https://github.com/user-attachments/assets/7e62aad8-7cdc-430c-b559-e9fc40bd808e)

## Creating non-head NPC parts

Sometimes you can see skin/clothing that needs to match between the head and other parts of the NPC. As a result, all NPC parts must obey the same palette rules as the head! For now, we don't allow customization of these other parts, so you just need to make sure that any colors that are not shared with the head are using a different part of the palette. As an example, here is an arm that shows skin:

![MagicaVoxel_bfAsqxskik](https://github.com/user-attachments/assets/51e08fe4-235a-4c97-a14f-8a1f12f31061)

See that the palette below mostly matches the palette entries for the head too. But you can also place additional colors that are not needed for the head outside of that area, if needed. We may improve this in the future.