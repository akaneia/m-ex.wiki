# Stage File
The stage file (GrXx.dat) holds all of the stage's assets and parameters. Each are contained in a separate node, detailed below.

## Collision Data
The collision data contains every interactable surface on the stage. This includes ground, walls, and ceilings. You may also define which ground is passable (platforms) and which ground can be grabbed (ledges). To view and modify the collision data, open the **coll_data** node in the stage file.

**Note**: It is recommended move the viewport to the side of the window so you are able to view the collision as you make edits.

![](https://user-images.githubusercontent.com/17839618/182974087-295a741b-77aa-42f0-bee0-539c34cbd34e.gif)

### Collision Groups
#### About:
Stage collision may be split into multiple groups. This is done for a few reasons:   
1. It helps the game run smoother, as it will only check for collisions with groups the object is in proximity of.
2. Groups can be linked to joints to allow for moving terrain.

**Note**: If your stage does not consist of moving terrain and is completely stationary, you should only require 1 collision group.

#### Adding a Collision Group:
To begin adding collision to your stage, you must first add a collision group. Do this by selecting the green arrow icon under the Groups tab.

![image](https://user-images.githubusercontent.com/17839618/183236741-18be0fdf-0cf7-43c3-b576-dca35aaf1b6e.png)

### Collision Lines
#### About:
Stage collision is comprised of many individual lines. These lines connect together and by customizing each line's parameters (detailed below), create a complete and interactable terrain.

#### Adding Collision Lines
1. To add collision lines, you must first select the group to add it to. Under the Groups tab, highlight the Polygon Group you wish to add collision to and select the Lines tab to begin adding collision lines. **Note**: it is recommended to toggle the **Show All** button off, so you only see the collision for the group you are editing.
2. In the lines tab, **without selecting any existing lines**, click the **Add** button to add the first line in the group. You should now see a line appear at the origin. Use the values below to adjust the position and behavior of this line.
   * **X1, Y1** - affects the position of the first vertex of the line.
   * **X2, Y2** - affects the position of the second vertex of the line.
   * **DynamicCollision** - will automatically set the CollsionFlag based on the line's slope (e.g. facing up = ground, facing down = ceiling).
   * **CollsionFlag** - defines whether the line is ground (top), wall facing the right (right), wall facing the left (left), or ceiling (bottom).
   * **Flag** - assigns the line to be passable like a platform (DropThrough), or to be grabbable like a ledge (LedgeGrab). If neither, set this to 0.
   * **Material** - affects the behavior of the objects that interact with this line (footstep sound/graphic and friction physics).   

   To add a new line to the current one, ensure the current line is highlighted and select the Add button again. This new line's **X1** and **Y1** will be equal to the previous line's **X2** and **Y2**, as they are connected. You should only need to adjust **X2** and **Y2** on the new line.
 
   **IMPORTANT** - lines **must** be added in a certain direction so they face the right way!
   * **Ground** - left to right.
   * **Right-facing Wall** - top to bottom.
   * **Ceiling** - right to left.
   * **Left-facing Wall** - bottom to top.

   ![image](https://user-images.githubusercontent.com/17839618/183237639-c93cb5f1-e5da-4b0e-b982-55eed96bd9bf.png)
3. Once all lines in the group have been added, you must manually update the **group's range**. Head back to the Groups tab, select the collision group you have just modified and select **Options -> Calculate Range**.

   ![image](https://user-images.githubusercontent.com/17839618/183237796-0e688fa7-c296-4bfb-ba60-b26b19cef3e0.png)


## Map GObj's
Stages are made up of individual map gobj's. It is common for a stage to be split into multiple map gobj's such as background, foreground, moving objects that have collision tied to it, and any individual objects that the fighters can interact with. Note that the first map gobj is always reserved for the stage's **General Points**.

Map gobj's can be added by highlighting the **ModelGroups** node under **map_head** and clicking the ellipsis on the ride side of **Array**.

**Important**: HSDRaw does not currently update the amount of map gobjs, this must be done manually by selecting **map_head** and editing offset 0xC in the **Hex View** under **Property View**

![image](https://user-images.githubusercontent.com/17839618/183229081-a4a0ab0e-5fb9-4975-b281-4c1d66995a1d.png)

Each map gobj may contain a model, joint animation, material animation, and collision link (among other less important data). Each of these will be detailed below.

### Model
   The map gobj's model is a JObj, much like all other models in the game. 

### Joint/Material Animation
   Map gobj may contain both a joint animation and a texture animation. Its also possible for a map gobj to contain multiple sets of animations. Animations can be changed by stage code, which will be discussed in the **Stage Programming** section.

### Moving Collision
   **Collision groups** can be linked to joints in a map gobj. When this is done, the collision will adhere to the joint's position, size, and rotation. Use this to create moving objects and platforms. Its recommended to use this [template map gobj](https://cdn.discordapp.com/attachments/265303000023564288/1005342363713032223/mapgobj.dat), as it already contains the data required to link a collision group. Right click a map gobj and choose replace to import it.

   To assign a collision group to a map gobj's joint, select the **CollisionLinks** node and click the ellipsis next to **Array**. Add an entry for each collision link. Set the **CollisionIndex** to the **Polygon Group** index in **coll_data**, and set the **JOBJIndex** to the map gobj's joint index you want it to be linked to. **UnknownIndex** should be set to **-1**.

![image](https://user-images.githubusercontent.com/17839618/183235181-2eaacb43-365c-4ce4-9672-3c66b4ba77cd.png)
![coll link](https://user-images.githubusercontent.com/17839618/183235828-6d231022-1c18-405a-a37f-94e9b0681f36.png)

It is worth noting that the entire collision group will be be moved directly to the joint's position, so if you wish to **offset** the collision from the joint, you should adjust its position in the collision group.

**IMPORTANT: The number of collision links must be manually updated! Modify the **CollisionLinkCount** value by highlighting the map gobj and going to the Property View**.

![image](https://user-images.githubusercontent.com/17839618/183238219-170b192a-cf71-4f23-bdca-7d0f0687a8fe.png)


## General Points
**Placeholder**.

## Params
**Placeholder**.

## Item Data
**Placeholder**.

# Stage Programming
**Setup the m-ex development environment by following the guide [here](https://github.com/akaneia/m-ex/wiki/MexTK-Setup)**.

**Placeholder**.