# Contents
  
[General Style](#general-style)  
- [Color](#color)  
- [Metrics](#metrics)
- [The Squint Test](#the-squint-test)

[Material Guide](#material-guide)
- [Natural Materials](#natural-materials)
  - [Dirt](#dirt)
  - [Grass](#grass)
  - [Rock](#rock)
  - [Trees](#trees)
  - [Moss](#moss)
- [Synthetic Materials](#synthetic-materials)
  - [Brick](#brick)
  - [Wood](#wood)
  - [Metal](#metal)
  - [Stone](#stone)
  - [Fabric](#fabric)
  - [Paint](#paint)

[Object Guide](#object-guide)
- [Architecture](#architecture)
  - [Walls](#walls)
  - [Floors](#floors)
  - [Ladders](#ladders)
  - [Doors & Windows](#doors--windows)
  - [Stairs](#stairs)
  - [Roofing](#roofing)
  - [Details & Trim](#details--trim)
- [Furniture](#furniture)
  - [Chairs & Benches](#chairs--benches)
  - [Tables](#tables)
  - [Storage](#storage)
  - [Workstations](#workstations)
[Props](#props)
- [Small Props](#small-props)
  - [Books & Paper](#books--paper)
  - [Tableware](#tableware)
  - [Technology](#technology)
  - [Debris](#debris)
- [Large Props](#large-props)
  - [Crates](#crates)
  - [Barrels](#barrels)
# General Style
We are striving for a realistic voxel style, to complement our awesome lighting and rendering. Colors and tones should reflect the real-life objects they are based upon, and they should take full advantage of our 9x9x9 basic block size for small details.

Before constructing a set of architecture, furniture or natural formations, consult this guide to ensure that your work will be congruent with the overall look of the game.

## Color

Colors should not be chosen arbitrarily, as slight variations can prevent two voxels from being used in the same level. Generally, Voxlands desaturates colors from MagicaVoxel, but this is good! Therefore you should look to keep most materials at a mid-level of saturation. Certain materials such as textiles, paints and signage may want to go slightly more saturated, but in most cases, keep it muted.

On the 4 rotational sides of the block, the micro-variations in detail should be different every time. This way, level designers can rotate the block and get a different appearance each time.

**Colors will be broken down to an RGB value from 0 - 255.**

Over the course of this guide, I will be using various terms to refer to the relationships between colors. [This](https://www.canva.com/colors/color-wheel/) website has a really nice visualiser to help you chose colors.

### Complimentary
Combinations that directly oppose each other on the color wheel, but match saturation. This combination creates contrast.

![image](https://github.com/aardappel/matvoxels/assets/73761304/67bd0102-ffcc-4608-897f-d26ab7f84369)

### Monochromatic
Combinations that take lighter and darker tones from a central color. Good for making a material look harmonious.

![image](https://github.com/aardappel/matvoxels/assets/73761304/de0ebb75-694a-46f7-b89b-49610cf70832)

### Analogous
Combinations that take colors from the left and right of a central color. This creates a sense of unison and eye-catching visual interest.

![image](https://github.com/aardappel/matvoxels/assets/73761304/ff49f6eb-2bb0-4e7c-8763-3faac3b4ec33)

## Metrics

Where appropriate, consult these metrics to help you size your objects correctly.

* 1 Block
  * Stair step (bottom step should be 4vx high)
* 2 Blocks
  * Chair Seat Height
  * Bed Height
  * Coffee / End Table Height
* 3 Blocks
  * Dining Tables
  * Workbenches

## Emissives
For lighting and glowing voxels (like ooze), emissive colors must be used.

## The Squint Test
Consider how your work looks detached from its cube-y limitations. In the image below, the squint test reveals a stylized, fantasy dwelling that would fit in a game like _Stardew Valley_ or _The Legend of Zelda: Link's Awakening (2019)_.

![CartoonHouseExample_CLEAR](https://github.com/aardappel/matvoxels/assets/73761304/74ec9143-d8d4-462b-b3a0-a9af4185054a)
![CartoonHouseExample_BLURRY](https://github.com/aardappel/matvoxels/assets/73761304/2cf669e0-e59c-4d81-ba0a-d094feb1cf77)

Now see how this house could be a photograph. It takes advantage of a smaller & more frequent details, muted colors and textural noise to convey this.

![RealisticHouseExample_CLEAR](https://github.com/aardappel/matvoxels/assets/73761304/72291aad-f288-485a-9a95-e3ab92d7dee5)
![RealisticHouseExample_BLURRY](https://github.com/aardappel/matvoxels/assets/73761304/4a43b496-961c-4706-b968-7b8e14ba9102)

# Material Guide
This guide will help you with laying out the design of your voxels, and selecting colors.
## Natural Materials
### Dirt
### Grass
### Rock
### Trees
### Moss
## Synthetic Materials
### Brick
Brick voxels comprise of two material areas, brick and mortar. Small bricks should have a self containing pattern of brickwork, but medium and large bricks may span multiple blocks. **The following diagrams are viewed from the side.**
- Structure
  - Small Bricks
    - Designed with three layers of bricks (2vx high) and three layers of mortar (1vx high). Start with a layer of mortar at the bottom of the block and layer upwards like so. Bricks may be as long or as short as you like, but the height of the bricks and mortar should be uniform. You may choose to offset the bricks pattern or choose an ordered, symmetrical look.

![image](https://github.com/aardappel/matvoxels/assets/73761304/219fbbc3-7780-41bb-be03-2505cc7f0d75)

![image](https://github.com/aardappel/matvoxels/assets/73761304/5a9af135-f471-4577-9aac-55c786a7fd40)

Fully 3D bricks at this scale could look strange. Consider making small brick blocks flat. **Also note that the vertical mortar never touches the left or right sides of the block - this is to allow for easy rotation.**

  - Medium Bricks
    - Designed with two layers of bricks (4vx & 3vx high) and two layers of mortar (1vx high). Start with a layer of mortar at the bottom of the block and layer upwards like so. Bricks may be as long or as short as you like, but the height of the bricks and mortar should be uniform. Note that medium bricks can be mixed in with larger bricks for more incidental-looking construction.

![image](https://github.com/aardappel/matvoxels/assets/73761304/b1e72b30-2086-4486-a19e-4aa7b8b8c216)

![image](https://github.com/aardappel/matvoxels/assets/73761304/e38476e1-0b1a-4229-b677-95d83cbfebd8)

Medium bricks may benefit from being fully three-dimensional, so consider lowering the mortar around the bricks by 1vx.

  - Large Bricks
    - Designed with one layer of brick (8vx high) and one layer of mortar (1vx high). To create a tileable pattern of brickwork (similar to the small and medium bricks), you will probably need multiple blocks laid out like so, but creativity is always encouraged.

![image](https://github.com/aardappel/matvoxels/assets/73761304/0b04a961-0b02-4f31-8ea7-6391d0503d87)

![image](https://github.com/aardappel/matvoxels/assets/73761304/3581197b-217b-4409-8bff-8474916f5223)

Large bricks may benefit from being fully three-dimensional, so consider lowering the mortar around the bricks by 1vx.

- Color
  - The color of the brick and mortar must be considered simultaneously. We do not want stong contrasting lines between them, rather subtle differences in tone should convey the two different materials. Though you may want different colored bricks in a given set, you may choose to keep the mortar the same color.
1. Start with any suitable, muted brick color and chose a neutral tone (of similar vibrance) for the mortar.
2. Select two extra colors for bricks and one extra color for mortar monochromatically, and apply highlights and contour to your design.

In this example, the contrast between the color of the brick and the mortar creates the impression of heavy lines, something we want to avoid.

![image](https://github.com/aardappel/matvoxels/assets/73761304/09194f35-d167-466c-91d2-47bf3e097c73)

Here the colors have been brought more in line with each other, and the effect is a more neutral and harmonious block.

![image](https://github.com/aardappel/matvoxels/assets/73761304/00436821-e56c-4f93-bb33-d5820a0aeadb)

![image](https://github.com/aardappel/matvoxels/assets/73761304/16bb9af0-a4c0-4339-a23a-ad054a6393ca)


### Wood
- Structure
  - Planks
    - For floors, planks of wood should be buildable from multiple, three-dimensional blocks. **The following diagrams are viewed from the above.** For one thick plank of wood you will need at least 3 blocks: Left End, Middle & Right End. They will be arranged like so -

![image](https://github.com/aardappel/matvoxels/assets/73761304/f31ea5c3-5ae6-4521-8003-f39a97e492c5)
![image](https://github.com/aardappel/matvoxels/assets/73761304/2e39456c-c6dd-4ecf-a45a-2cd19121d295)
![image](https://github.com/aardappel/matvoxels/assets/73761304/9ae4a5c8-5e99-4fd5-ae6c-892f79644474)

For thin planks, you will need at least 3 blocks: Top End, Middle & Bottom End. They will be arranged like so -

![image](https://github.com/aardappel/matvoxels/assets/73761304/a70ee8ed-f667-4f66-963c-0a5f92e5701f)
![image](https://github.com/aardappel/matvoxels/assets/73761304/d5ed30e3-026f-4814-b621-0843487e271d)
![image](https://github.com/aardappel/matvoxels/assets/73761304/724aa9af-8480-4065-9beb-76d8bb72473c)

Please note that wile three is the minimum, variations are always welcome.

**Remember that the areas between the planks should be inset by 1vx**

Is in life, sometimes a floor is also a ceiling, so your constructions should work as both. Consider if your set would benefit from having exposed wood beams, or ornate panelling underneath your planks. Maybe your planks have rotted and have holes in. Get freaky with it.

![image](https://github.com/aardappel/matvoxels/assets/73761304/f3223a26-a2c5-453e-a7d4-3430accf654e)
![image](https://github.com/aardappel/matvoxels/assets/73761304/fbbf6de9-c79f-4f47-a46d-13c6c182ad9f)

- Color
  - There are three colors of wood to choose from; light, medium and dark. Other colors can be chosen but be aware that they may not gel with other assets, so avoid deviating from these colors too much. Variance colors should reflect the grain of the wood and be drawn onto the blocks in short lines, rather than as random dots of color.
  - For the inset lines between the planks, use the darker variance color. Remember that our ambient occlusion will add darkness in post, so you do not need to add it to the block.

**1. Light Wood (Birch, Ash)**

![image](https://github.com/aardappel/matvoxels/assets/73761304/46c11511-c0d5-4d78-a4e9-3b2c75e4894b)

**Main Color**

147 112 80

**Variance Colors**

156 116 81

150 109 80

138 101 75

**2. Medium Wood (Oak, Maple)**

![image](https://github.com/aardappel/matvoxels/assets/73761304/ace9fbac-2bc5-4ba7-8461-7596289133d9)

**Main Color**

108 81 56

**Variance Colors**

112 85 61

109 79 56

102 76 57

**3. Dark Wood (Mahogany, Walnut)**

![image](https://github.com/aardappel/matvoxels/assets/73761304/6862d6ab-12d2-4ee2-91aa-e7b960dafd94)

**Main Color**

85 62 39

**Variance Colors**

87 64 41

80 58 38

80 57 35

![image](https://github.com/aardappel/matvoxels/assets/73761304/f7e494ac-3dbe-44fd-b700-91da38425db1)

### Metal
- Structure
  - Grates
    - Metal grates can be used for walkways, please see fences and bulkhead below for metal walls. **The following diagrams are viewed from above.** They should be laid out like so; with a centre block, a corner block and an edge block.

![image](https://github.com/aardappel/matvoxels/assets/73761304/e02b137e-ddb6-4e42-8980-0d956b086214)
![image](https://github.com/aardappel/matvoxels/assets/73761304/0e7e3a3b-9f61-484a-a6e8-50936eaa6e3b)
![image](https://github.com/aardappel/matvoxels/assets/73761304/d2ac25da-498b-450e-875a-6486f1830004)

![image](https://github.com/aardappel/matvoxels/assets/73761304/f22ceef6-5209-4fdc-9ce9-0a71894b0fab)

Flooring should always occupy the highest layer of voxels in a block.

   - Fences
     - There are multiple real-world fences you could choose to emulate here. Security fences, chain link, wrought iron etc. Generally, fences with vertical poles should have a 5vx gap between them to allow the player to peek through, but this is not a critical rule.

This security fence was built from alternating blocks that contain one and two vertical poles.

![image](https://github.com/aardappel/matvoxels/assets/73761304/ffbdf7f9-209a-4bfa-8735-ea7b692dc79d)

This chainlink fence is built of diagonal single voxels, lined with edge, corner and top blocks.

![image](https://github.com/aardappel/matvoxels/assets/73761304/93a8bd81-4c68-4328-8154-958d2859a46b)

This wrought iron railing is built in a similar way to the security fence, but has more ornate detailing.

![image](https://github.com/aardappel/matvoxels/assets/73761304/43aaa540-b22c-4aee-9056-cb46b7f2a11f)

- Color
  - Colors should be chosen with they type of metal in mind. I have collated below some guides on what various metals look like in our game.

**1. Iron**

![image](https://github.com/aardappel/matvoxels/assets/73761304/d053407b-373d-41d1-a03a-89199ce57dce)

**Main Color**

78 75 75

**Variance Colors**

85 81 81

81 87 87

76 72 72

72 68 68

**2. Aluminium**

![image](https://github.com/aardappel/matvoxels/assets/73761304/fb760258-cb17-4070-a5e8-c6d4ad791826)

**Main Color**

87 88 91

**Variance Colors**

92 93 96

86 87 90

79 80 84

73 74 78

**3. Steel**

![image](https://github.com/aardappel/matvoxels/assets/73761304/25ce04fc-0629-434b-a6c0-abad51152f58)


**Main Color**

134 139 144

**Variance Colors**

141 143 152

131 135 144

121 126 137

111 118 129

**4. Copper**

![image](https://github.com/aardappel/matvoxels/assets/73761304/e39a7900-b15a-4460-a24b-d47f5bb1a965)

**Main Color**

125 81 54

**Variance Colors**

120 83 63

116 78 57

112 73 52

108 68 46

**5. Bronze**

![image](https://github.com/aardappel/matvoxels/assets/73761304/8514bd6a-cd74-43c2-8b2c-1b6cc578a356)

**Main Color**

98 74 51

**Variance Colors**

103 81 60

99 77 55

96 72 51

92 68 46

**6. Silver**

![image](https://github.com/aardappel/matvoxels/assets/73761304/f789bfd7-1aa1-4f41-b527-866faf904faa)

**Main Color**

111 111 111

**Variance Colors**

118 118 118

109 109 109

99 99 99

90 90 90

**7. Gold**

![image](https://github.com/aardappel/matvoxels/assets/73761304/a619edb4-7517-49b9-8a9f-501250d3ed19)

**Main Color**

143 129 76

**Variance Colors**

143 129 82

139 125 78

136 120 74

132 116 70

**Rust & Damage**

For Iron, Steel and Copper exposed to weather and time, rust may accumulate. In any metal you make, it would be good to make some rusty variants for visual interest.

**1. Iron and Steel Rust**

![image](https://github.com/aardappel/matvoxels/assets/73761304/ed740c7a-910c-4f7e-819f-66cc2c9e11c0)

122 77 30

113 71 30

127 81 35

**2. Copper Rust**

![image](https://github.com/aardappel/matvoxels/assets/73761304/b8865d50-8053-4aaa-b0de-0680712f5a62)

57 111 97

53 104 91

62 119 103

![image](https://github.com/aardappel/matvoxels/assets/73761304/29473d31-cd42-4e29-a7e0-64c1055f089d)

### Stone

- Structure
  - Masonry
    - Similar to brickwork, masonry should take advantage of the all three dimensions of the block, and feature inset faces and detailing. Consider the difference between these two builds. Doesn't the one on the left make you go _eww_?

![image](https://github.com/aardappel/matvoxels/assets/73761304/896e443a-3990-44c1-b611-7b18bd440d36)


- Color
  - There are only two _natural_ colors to chose from. You may absolutely change the hue of these values for different builds, but if the aim is to build something congruent with the landscape it lives in, it should be constructed of the two color profiles below.

  - Also note how rather than a rather dappled pattern over the whole surface, the colors on stonemasonry should accentuate the geometry. Use the lighter and darker colors to line the edges of slabs and to imply form.

**1. Grey Stone**

![image](https://github.com/aardappel/matvoxels/assets/73761304/3be6e141-cec1-4f00-903d-1e52608a63c4)

**Main Color**

115 115 115

**Variance Colors**

121 121 121

109 109 109

96 96 96

**2. Beige Stone**

![image](https://github.com/aardappel/matvoxels/assets/73761304/208a822e-5780-4455-a9e4-6da34f9eeb64)

**Main Color**

178 167 151

**Variance Colors**

183 170 155

173 157 138

163 144 121


![image](https://github.com/aardappel/matvoxels/assets/73761304/6a6a149c-0a3e-43e8-b12f-b23a119f5a32)


### Fabric
- Structure
  - Curtains & Hanging Fabrics
    - Anything that needs to convey dangling cloth should be built to (or similarly to) the following specifications -

**Viewed from the top**

  - Closed Curtains

![image](https://github.com/aardappel/matvoxels/assets/73761304/bf40630e-7926-4fa1-b936-c747753be378)
![image](https://github.com/aardappel/matvoxels/assets/73761304/c364871d-9ca9-4953-b931-d24fde25b976)

These blocks should be designed to be built next to, and on top of, seamlessly - depending on the size of the fabric.

  - Open Curtains

![image](https://github.com/aardappel/matvoxels/assets/73761304/61b2be11-4012-4a1b-be79-d9540deec3f6)
![image](https://github.com/aardappel/matvoxels/assets/73761304/dedd7b93-1ca7-4d8b-89d0-9e703194144a)

Here is an example of what some completed curtains could look like -

![image](https://github.com/aardappel/matvoxels/assets/73761304/59a6a542-9aa6-4c2f-b766-af4131022ec5)

  - Carpet
    - Carpets should be built as whole blocks and as 1vx thick tiles, like so -

![image](https://github.com/aardappel/matvoxels/assets/73761304/f878181a-3305-4073-aa37-4a19dcb92d03)

This is so carpets can be placed on uneven surfaces, like planks. Without this functionality, carpets would break the illusion.

![image](https://github.com/aardappel/matvoxels/assets/73761304/7c7f5085-ef75-444b-9e23-d8c309f38860)

See how the carpet on the left appears to envelop the planks, rather than sit on top of them as on the right. 

- Color
  - Fabrics are suitable for colors of higher saturation, due to the fact that they will likely be used more sparingly than architectural or natural materials. They should still be naturalistic, but some colors here could be more vibrant.

  - Given the nature of this, there are no default textile colors.

### Paint

- Structure
  - Paint is applied to the top of a surface, so would usually look like a flat color. Where it gets interesting is when paint peels or deteriorates.

- Colors
  - Paint is differentiated from textiles and other materials by being a totally flat color with no variance.
  - Surface damage is deliniated by two variance colors (one slightly lighter, one slightly darker).
  - Subtle shadowing has been painted one voxel below the paint.

![image](https://github.com/aardappel/matvoxels/assets/73761304/d32576af-ebd5-4a42-a49c-bd31d661d40c)

![image](https://github.com/aardappel/matvoxels/assets/73761304/cc465ea9-48ef-4ad9-ae5d-3d88075a140a)

![image](https://github.com/aardappel/matvoxels/assets/73761304/05ed7aab-f704-4a66-b9ed-14be835f6326)


# Object Guide
## Architecture
### Walls

For any block designed to work as a wall, the outer-most layers of voxels should be mostly filled. This is so level designers can place objects that go up to the boundaries of a given room.
You must also consider north, south, east, and west sides. Ideally, each side would have slightly different detailing, so level designers can create variation in surfaces.
In instances of three-dimensional blocks, you will only have two useable sides (to prevent holes in mortar along the edges of the block). In these cases, consider making two versions of the block.

### Floors

Floors should always, at least, completely cover the top layer of voxels in the block. Thin floors may only need one or two layers, but you can use the whole block for your designs.
Any floor you make may also have to work as a ceiling, so consider adding visual interest to the underneath of your floor blocks to accommodate this.

### Ladders

Ladders must be built with their climbable side in the -X and +X direction in MagicaVoxel.

![MagicaVoxel_EFbUYvCWKq](https://github.com/aardappel/matvoxels/assets/1245315/f9f48d2f-b3c0-4118-9601-bb3a892007ac)

### Doors & Windows


### Stairs
### Roofing
### Details & Trim
## Furniture
### Chairs & Benches
### Tables
### Storage
### Workstations
# Props
## Small Props
### Books & Paper
### Tableware
### Technology
### Debris
## Large Props
### Crates
### Barrels
### 