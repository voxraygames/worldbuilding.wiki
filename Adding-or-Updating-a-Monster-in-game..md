Start game
Open ‘esc’ menu
Goto animation editor

![image](https://user-images.githubusercontent.com/117214/196791549-5987bcb1-6e03-4cfe-8ed5-84de5e91bc6b.png)

With the animation editor open there is now a character drawn in the world
This character is in mid air and at the center of the world, the skeleton drawn over is visible through terrain.

![image](https://user-images.githubusercontent.com/117214/196791607-41ce06d7-e701-45aa-aff3-14950fcfd8b5.png)




To add a new monster type go to ‘Manage Mapping’
Add give a the name of a the new monster + _mapping

![image](https://user-images.githubusercontent.com/117214/196791662-88072e81-0d9f-4220-b56e-8261ad57a6ee.png)


Then press ‘Copy

Then select the newly created monster mapping in the dropdown

![image](https://user-images.githubusercontent.com/117214/196791697-ee80afae-9507-4c60-9a96-86d1ec344e25.png)


In ImportModel we now put the asset name (the .vox name without the extension and with the path relative to the game)

![image](https://user-images.githubusercontent.com/117214/196791738-adcf89e1-3344-407f-8374-c736fde290ec.png)


Ensure that the model is centered properly in the vox file.

(before)
![image](https://user-images.githubusercontent.com/117214/196791785-8f7ce565-14ec-44eb-9a2b-27b64be7c00d.png)

(after)
![image](https://user-images.githubusercontent.com/117214/196791873-d3aef17a-5312-440e-bb3e-36c9c69a83b9.png)


Also ensure they are standing on the ground

![image](https://user-images.githubusercontent.com/117214/196791932-385708c3-bcbe-434a-a33d-f3598b38e001.png)

Set the Animation to ‘walk’ and then try out the available Mapping Pose entries to see if one is a perfect match or which comes closest.
![image](https://user-images.githubusercontent.com/117214/196792263-22d4776d-8b19-43bc-a386-b4cf03699dfe.png)

![image](https://user-images.githubusercontent.com/117214/196792056-84705b51-0377-4cfd-b249-61c210d89d87.png)


This need a bit of fine tuning.

Select the ‘Mapping Pose’ as the ‘Animation

Enter a name for the new pose:
![image](https://user-images.githubusercontent.com/117214/196792539-4559abb3-8983-4d6d-8de4-7ea6bc929600.png)


And press Copy and select the animation.
Also set this new name as the Mapping Pose on the Mapping


Let’s now fine time the skeleton

select the relevant Bone
Select the relevant _pose in the  Animation dropdown
Select the relevant Mapping
![image](https://user-images.githubusercontent.com/117214/196792589-b6fa855b-07ba-44db-995e-83110663c3e1.png)


With the bottom group we can move the effector point of a bone.

Lets, start with the head, we pick the ‘head’ bone in the top dropdown.

This turns the top bone in the skeleton red.

Bones work a bit weirdly, they are a line from where they connect, to where they pivot.
For the head a good place for the pivot of the head bone is at the base of where the skeleton attached to the head, perhaps a little bit forwards of that.

It helps to move the camera around a bit, from the side, from the front, from the top, especially with the y level aligned. 

You move the pivot with the controls at the bottom of the Animation Editor, the controls on the right side control the speed of change and allow for precise tuning.
Coordinates are in voxels, ie. tile distance times 9

Lets check the animation

Pick the ‘walk’ animation in the Animation dropdown
Select the mapping we’re working on in the Mapping dropdown

Press the ‘Run’ button 

![image](https://user-images.githubusercontent.com/117214/196792699-b70b5b85-0fc3-499c-8c65-ccd7f7fc080f.png)


To add a monster to the game current open the sourcefile ‘monsters.lobster’
Then copy a function like new_pig_big_monster_settings() or which ever existing type matches the new one close enough
And change the values appropriately.

![image](https://user-images.githubusercontent.com/117214/196792768-e6bea941-8b60-4929-a37a-529e27f3771f.png)


(pigs/meat_4_ooze should be ooze/meat_4_ooze)

Then add this settings to the known types in Monsters::init()

![image](https://user-images.githubusercontent.com/117214/196792814-0fb9ca57-1128-4966-b8ba-cec7838bfa60.png)

![image](https://user-images.githubusercontent.com/117214/196792872-fd7b2bd8-e9f1-4a8a-9316-306efe947142.png)

# Adding a skeleton 

1: Open the animation editor and locate the monster in game

![screenshot-2022-11-21-09-28-07](https://user-images.githubusercontent.com/107176151/204256393-55b1cf05-4baa-4c3f-835b-d3d88ab97b03.jpg)

2: Select the ‘Torso’ bone and the ‘Animation’ and ‘Mapping’ of the monster you want to edit.
![image](https://user-images.githubusercontent.com/107176151/204256709-a0ac5dda-5139-47ab-a1a1-b1bdd7b97329.png)
3: Open Bone mapping and copy the location of the .vox file from the ‘asset’ line. 
Be sure to not copy the :torso affix.
![image](https://user-images.githubusercontent.com/107176151/204256914-53850f0c-6586-4908-b44a-1d7a3f5cf7fb.png)
4: Paste this into ‘ImportModel’ line above Bone Mapping and press import. This will reimport any change you made to the .vox file. This should be done any time the .vox file is changed.
![image](https://user-images.githubusercontent.com/107176151/204257008-7e4f69b4-238b-410e-81d3-d6e0c3f6cd0c.png)


