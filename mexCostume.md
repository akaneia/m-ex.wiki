# About

mexCostume is an optional symbol that exists in the fighter costume .dat file. It is an m-ex feature that allows you to add "accessories" to a fighter's model. They are separate from the fighter's models and are attached to the fighter during gameplay. These accessories are unique because they can have dynamic physics applied to them.

mexCostume can also be used to define custom **visibility** and **material lookup tables** for the fighter's model (more info to be added later).

# Installing Template File

* Download the template mexCostume symbol [here](https://cdn.discordapp.com/attachments/265303000023564288/1004968436834770964/mexCostume.dat).
* Open your fighter costume .dat in HSDRaw.
* Select Edit->Add Node->From DAT File ↓

    ![image](https://user-images.githubusercontent.com/17839618/182965666-eaab0854-1d3a-451c-83b7-7439c1a281a4.png)

# Accessory

## Preparing Your Model
1. Ensure your accessory model has **two** joints at the root of the skeleton. 
   * Joint_0, known as the **attach joint**, will be attached to the fighter during gameplay. Any edits made to this joint's position, scale, or rotation will not appear in game, as they will be overwritten with the current values of the fighter's joint it is attached to.
   * Joint_1, known as the **offset joint**, will be used to **offset** the accessory from Joint_0 (the fighter's position). This is to ensure the accessory sits nicely on the fighters body. 
   * Example: ↓ (**attach joint** and **offset joint** may be in the same position for you, that is fine and will be addressed in the coming steps)

     ![image](https://user-images.githubusercontent.com/17839618/183001671-7d36821a-97a7-49ef-b419-0f783987db06.png)


2. Recommended: Include a low poly version of the accessory in the model.

## Importing Your Model
* Import your accessory model onto the RootJoint node. ↓

   ![image](https://user-images.githubusercontent.com/17839618/182971443-9d31b69b-52b1-40d7-8e55-926fd351e4c2.png)

## Attaching Your Model
* Find a suitable joint to attach your accessory to (Hint: Select a joint in the hierarchy to see it's position). It may take some trial an error to see which bone works best for the location of the accessory. **Ensure the joint comes after Joint_4!**

   ![image](https://user-images.githubusercontent.com/17839618/182973136-0f31ab37-0e7f-479d-91fa-f80d93419714.png)
 
* Highlight Array_X_(MEX_CostumeAccessory) and view the property window. Change the AttachBone to the joint index you chose.

   ![image](https://user-images.githubusercontent.com/17839618/182972485-88291c8b-04e1-4fab-a625-37b12716b394.png)

## Offsetting Your Model
Now that the AttachBone is set, the accessory will be moved to that joint's position in-game. We are going to emulate that in HSDRaw so we can accurately offset the model.

* Move the viewport tab to the right side of the window: ↓

   ![ezgif-3-23d2bf55ee](https://user-images.githubusercontent.com/17839618/182974087-295a741b-77aa-42f0-bee0-539c34cbd34e.gif)

* Open the **fighter model** and the **accessory model** and select **Render in Viewport** for both: ↓

   ![image](https://user-images.githubusercontent.com/17839618/182974166-bdd006e3-0efd-4b0f-b710-c909a5746619.png)

* Both the fighter model and accessory model should be visible in the viewport.

   ![image](https://user-images.githubusercontent.com/17839618/182975053-697780fd-8ff2-423a-bc5e-094f35acc128.png)

* Select the fighter's joint to highlight it in the viewport and hide all objects belonging to the fighter.

   ![image](https://user-images.githubusercontent.com/17839618/182975779-9e611b4c-20ee-49b0-ba35-61305ba4d39a.png)

   ![image](https://user-images.githubusercontent.com/17839618/182975782-ec949695-603e-46f2-aff5-8ddc23285941.png)


* Open the accessory model's tab and begin manually moving Joint_0 on the accessory to the fighter's joint you selected earlier. This is a tricky process and will require trial and error and slight adjustments.

   ![image](https://user-images.githubusercontent.com/17839618/182993677-9c39d671-f5ff-496d-855e-705bb8850dd8.png)


* Once the accessory's Joint_0 is at the fighter's joint's position, show all meshes belonging to the fighter.

   ![image](https://user-images.githubusercontent.com/17839618/182976659-a7bbe582-4bab-4775-89d7-be34967cac1d.png)

* Select the accessory's Joint_1 and adjust its position, scale and rotation to best line up with the fighter's body

   ![image](https://user-images.githubusercontent.com/17839618/182993695-d0d77dd8-74b8-4072-a39d-71801006acc1.png)

## Visibility Tables
We must also define which meshes belong to the high poly model, and which belong to the low poly model. **Note**: if your model does not contain a low poly version of the accessory, use the high poly mesh index in the low poly table.

* Expand the LookupTable node to find the 4 different visibility tables:

   ![NVIDIA_Share_2022-08-05_00-34-30](https://user-images.githubusercontent.com/17839618/183002685-785461fc-68b8-4adf-bdbf-d9d2ad80814b.png)

* Expand each table 3 more times to find the LookupEntry node and adjust **Count** to the number of meshes that belong to this version of the model. After doing so, expand the Entries dropdown with the arrow and begin defining the mesh indices. (If the number of entries does not match the count, click another node and click the LookupEntry node again to refresh it). **Use the high poly model for MetalPoly and set **Count** to 0 for MetalMainModel.**

   ![image](https://user-images.githubusercontent.com/17839618/183002648-d11657e0-975d-4ee9-8101-3a7621e3982b.png)

## Setting Up Dynamics
If your accessory model is rigged for physics, you must define the amount of dynamic joints as well as initialize some parameters per joint.

* Highlight **Array_X_(MEX_CostumeAccessory)** and view the property window. Change **DynamicCount** to the amount of **joint chains** that will behave dynamically. For example, Marths cape is comprised of 3 joint chains:

   ![image](https://user-images.githubusercontent.com/17839618/182996808-462f0d1e-4269-46e2-8352-25b8f8b64198.png)

* Add a DynamicDesc for each **joint chain**:

   ![NVIDIA_Share_2022-08-04_23-41-46](https://user-images.githubusercontent.com/17839618/183000785-fc9a53d4-27f1-4279-a762-f6a8029a8a30.png)

   ![image](https://user-images.githubusercontent.com/17839618/183000658-03f79956-ad2a-43fa-9864-e26eb822d67d.png)

* Set the bone index for each **joint chain**. This will be the first joint in the chain that should **move**:

   ![image](https://user-images.githubusercontent.com/17839618/182998483-5dc37452-a880-443d-b0eb-9361565d6c06.png)

* Add a set of parameters for each joint in the chain **that should move**. **Warning**: These parameter values are largely unresearched, so currently its best to copy values from similar existing dynamic joints (Marth and Ganon's cape, Jigglypuff's bandana, Links cap, etc). Example: 

   ![image](https://user-images.githubusercontent.com/17839618/182999604-617170de-bbbf-4d55-977f-2e500de4e9a8.png)

   ![image](https://user-images.githubusercontent.com/17839618/182999775-b176149b-3aba-472b-bdd9-05c92964b0a6.png)

   ![image](https://user-images.githubusercontent.com/17839618/182999889-7d2a1d84-c688-4caa-be4a-3463ce0ad776.png)

# Material Lookup
* **TBD**

# Visibility Lookup
* **TBD**