Should there be any issues, the command file will pop up with an error.
Below are some examples of errors and how to fix them.

**Error:**
![image](https://user-images.githubusercontent.com/107176151/204257351-03fcf0e8-8995-49ae-b66f-8441a1a82e69.png)
.vox file uses and object rotation or flip that is not supported

**Fix:**
Open the .vox and select all nodes. Then click ‘reset rotation’ 
![image](https://user-images.githubusercontent.com/107176151/204257426-1bb898b3-e7ff-4f00-98da-2e62a018471e.png)

What should happen is all nodes return the their original rotation. So you can see this arm is rotated incorrectly now.

![image](https://user-images.githubusercontent.com/107176151/204257520-499c2116-9b69-4913-a8ac-630cbe8c3107.png)

Open the node that is incorrect, and rotate the actual voxels from inside the node

![image](https://user-images.githubusercontent.com/107176151/204257572-3624c9c1-49fd-46af-8e8e-9556414cbe32.png)

Save and reimport.

**Error: **
A node isn’t loading when importing in game.
Eg : Head is missing but everything else loads fine.
![image](https://user-images.githubusercontent.com/107176151/204257652-0d35897b-5254-4881-a996-0cad373ec425.png)

**Fix:**
Make sure all names are correct. As you can see this node has a typo. Rename and reimport.
![image](https://user-images.githubusercontent.com/107176151/204257728-0e5cf633-c911-45da-8769-58ff0349519e.png)

**Error:**
![image](https://user-images.githubusercontent.com/107176151/204257798-a3dd5f4c-a8a1-48b7-8732-33b68dd59961.png)
.vox uses a deduplication feature that is not supported

**Fix:**
Usually the arm or leg has been duplicated and flipped. Open up one of the legs and arms and make a single voxel change to fix this 
(Can delete or just paint a voxel)

**Error:**
normal and skeleton graphics are not of the same size and offset in the .vox file monsters/pigs/pig_big:head xyz_i{0, 0, 0} xyz_i{-2, 2, 0}

**Fix:**
Make sure the node size of the skeleton and head nodes are the exact same size and aligned perfectly in the .vox

