NOTE 1: This documentation is made to convert pedestrians from GTA V to GTA SA pedestrian. GTA V player and cutscene models might have different bones, so they will need specific scripts, I will make the scripts later. I belive that the entire process will remain the same.  

NOTE 2: Allways save copies of your progress on blender and 3ds max, so you don't need to restart the process if you make a mistake.  

NOTE 3: Scripts avalible on the folder "Game to Game" "GTA V to SA" "Convert gta v pedestrian to gta sa pedestrian"
-
Install [openiv](https://openiv.com)  
Download blender and install the scripts: [blender_io_GTA5Ped](https://github.com/lucasvinbr/blender_io_GTA5Ped) (Sollumz does not work for this) and  [DragonFF](https://github.com/Parik27/DragonFF)  


Export your ped model using open IV
![as](https://github.com/jessicanataliagta/mutare/assets/114711189/c152ea45-3007-406e-a803-8265dbd96d77)  
Note: it seems that not all skins are located in "x64e.rpf", some of them seems to be located in update/dlc .rpf files, so you will need to look by your own. Maybe RPF Explorer from CodeWalker might help you find it, since it has a global search by name. You can see the peds names on sites like [this one](https://forge.plebmasters.de/peds).  

Open the ped model on openiv (codewalker seems to give the wrong model name sometimes). In GTA V and IV the peds models have more than one body parts, so one pedestrian file is actually 3 or 5 peds merged into one. The body parts are not random, instead, it uses a logic by name like 001, 002, 003 so each part with 001 should fit the parts with the name 001. What you need to do is enable each body part until you get an entire ped, then copy the bodypart name and paste on a notepad.  
![as](https://github.com/jessicanataliagta/mutare/assets/114711189/1038137e-ca53-4f02-b616-c8ae503d2b15)  
Put a "_high" at end of each name.  
![as](https://github.com/jessicanataliagta/mutare/assets/114711189/cfa7fe12-bd40-402e-972c-800d73c9633a)  
Open "gtav_ped_build.py" on notepad (I recomend notpad++) and put the names in there.  
![as](https://github.com/jessicanataliagta/mutare/assets/114711189/b548e4bf-73d6-4d8f-866a-1e7d38972050)  
Still with the skin on OpenIV, see the corner, it shows the name of the texture file. Click on it.  
![as](https://github.com/jessicanataliagta/mutare/assets/114711189/c6f76916-a7de-434e-86d3-5559be4d2b86)  
Open the texture file and export all, in this case I use .dds format.  
![as](https://github.com/jessicanataliagta/mutare/assets/114711189/c395cb45-5327-4c35-926a-fe9e2c116b3e)  

Import the skin file on blender.  
![as](https://github.com/jessicanataliagta/mutare/assets/114711189/97fe1a86-74ac-40c3-8866-99455316c106)  
Go for the "Scripting" tab, drag and drop the "gtav_ped_build.py" there and hit the "play" button" on top.  
![as](https://github.com/jessicanataliagta/mutare/assets/114711189/bf432cd5-fc25-46c3-9572-91b02ac3e39d) 

In "Layout" tab, select the body parts, then textures to the body parts. Unfortunately the import script does not import textured models so we need to add textures manually. A weird thing is that in this importer, the materials don't even have materials ID, so if a body part has more than one texture I don't know how to assign textures to it, maybe you could try a script to separate the mesh by materials.  
![as](https://github.com/jessicanataliagta/mutare/assets/114711189/a1e50a0e-1c41-4ff0-be62-a2dd3ec43619)  

Press "Z" to enable the materials.  
![as](https://github.com/jessicanataliagta/mutare/assets/114711189/8c6f5fff-e703-4ae1-9900-d2ed99128b88)  

After your model is fully textured, export the skin as a .fbx but at export uncheck the "add leaf bones" option.  
![as](https://github.com/jessicanataliagta/mutare/assets/114711189/7ba6101e-5bce-486d-9754-205f17e7052c)  

Now hold "ctrl" and select the skeleton on the hierachy, click right mouse click and hit delete.  
![as](https://github.com/jessicanataliagta/mutare/assets/114711189/1fcf2f75-3d7b-4455-8d47-b35998963c9a)  

On the layout tab, click "A" on your keyboard, this will select all model bodyparts. Click "ctrl + J" this will merge the model into a single object.  
![as](https://github.com/jessicanataliagta/mutare/assets/114711189/06e11921-966b-4e8a-950a-3a0e03f8df3d)  


Export the model as a .dff file.  
![as](https://github.com/jessicanataliagta/mutare/assets/114711189/59186ee4-cbd9-41c1-9d28-2c5f18e42504)  

Now we are done with blender. Let's move to 3DS Max.  

On 3ds max is necessary that you enable the "Scene Explorer" window on the tools tab.  
![as](https://github.com/jessicanataliagta/mutare/assets/114711189/4530e142-620b-4a3e-b186-99498e8c2514)  

And to see textured models on 3D max you need to add a texture path on cutstomize > Configure Projects Paths and click on "Add" to select the folder with textures. What I do in my case is make a folder and allways add my textures there.  
![as](https://github.com/jessicanataliagta/mutare/assets/114711189/fb1a6d88-3e8d-4a51-aad2-94315f47a5b8)  

Now open the .fbx on 3DS Max, the texture will be broken like this:  
![as](https://github.com/jessicanataliagta/mutare/assets/114711189/1b47f674-d245-441d-a444-df56aea35608)  

The problem is, no matter wich export format or setting we use from blender to 3ds max, it allways breaks the textures. I don't know how to fix it properly. The only way I managed to fix it was by exporting as a .dff, but the .dff export tool do not support rigged characters, that's why I deleted the skeleton before.  

So, the .dff on 3ds max using RWIO.  
![as](https://github.com/jessicanataliagta/mutare/assets/114711189/36925ee8-dda9-4506-9477-2bc6e93e968a)  

With the dff model selected, add the "skin wrap" modifier.  
![as](https://github.com/jessicanataliagta/mutare/assets/114711189/6cd61d61-52b7-4e9f-8be4-b0dc673300e5)  

On the modifier click on "add", this will change the mouse cursor to some kind of cross, click on top of the fbx model parts to select it.  
At bottom of the modifier click on "convert to skin".   
![as](https://github.com/jessicanataliagta/mutare/assets/114711189/0ac054a3-9665-4ebf-9df0-0f42189ee7c1)  


 After that, you can delete skin wrap modifier and the fbx models parts with right mouse button > delete.   
![as](https://github.com/jessicanataliagta/mutare/assets/114711189/bca35600-c43c-49fc-babe-1dde5985f2df)  

Now we have the rigged model with textures on 3ds max.  
![as](https://github.com/jessicanataliagta/mutare/assets/114711189/d270dddb-0958-4448-ac1f-d7453d187da2)  

Now we need to pose the character. For that, just import a similar pedestrian model from gta sa. In my exemple I'm converting a female model and a similar pedestrian model is named "vbfycrp", so I will import that dff there. To see a full list of gta sa pedestrians, you can see [here](https://wiki.multitheftauto.com/wiki/All_Skins_Page).  

See, the arms positions are different between the skins.  
![as](https://github.com/jessicanataliagta/mutare/assets/114711189/f5f67f27-c131-4543-800d-7033b55e3756)  

Hide both models clicking on the "eye" icon on the scene explorer, then select the GTA V arm bone.  
![as](https://github.com/jessicanataliagta/mutare/assets/114711189/e759130a-14a0-4aed-b674-dc8f4dea1285)  

Now unhide the models, click right mouse button and click on the rotate box and slide the number to rotate.  In my case "20,0" on Y was ok. Make sure to remember the number you used, so you can use again on the other arm (otherwise it will lose the symmetry).  
![as](https://github.com/jessicanataliagta/mutare/assets/114711189/4b033f3e-a055-4f8a-9990-c2029ff2fa52) 

Again, hide the models, select the other arm bone, unhide the models, rotate the bone with the same setting.  
![as](https://github.com/jessicanataliagta/mutare/assets/114711189/841ef435-201f-43fd-b13f-32fec4291aad)  

I'm not sure, but maybe a 20,0 and -20,0 arm bone rotation will be enough on all cases. If it is, then I can probably make a script to auto rotate. I need to test it better first, for the moment, rotate manually.  

Now that our GTA V skin is posed, delete the original gta sa skin selecting the model and root on the scene explorer.  
![as](https://github.com/jessicanataliagta/mutare/assets/114711189/6c535b10-20ff-4ccc-9e33-816169b1a884)  

Attention: Make sure to save the scene as a .max file.  

Drag and drop the script "merge_gtav_ped_bone_1.ms" to the 3ds max.  

Now we will do the same task several times, so pay attention.  

Go the utilities tab, click on "more" and select "SkinUtilities", this will open a new window to import and extract. In this case click on "Extract Skin Data To Mesh".  
![as](https://github.com/jessicanataliagta/mutare/assets/114711189/e4cd9232-51a0-43c7-9119-c5db44c7e2a9)  

This will create a solid color model that start with "SkinData".  
![as](https://github.com/jessicanataliagta/mutare/assets/114711189/593cd061-91d9-4faf-a95c-9e497b100907)  

Now select the skin model and the skeleton, then delete them.  
![as](https://github.com/jessicanataliagta/mutare/assets/114711189/23df9b0a-e077-44ee-8690-2a3dbda892df)  

Now only the SkinData is left on the scene.  
![as](https://github.com/jessicanataliagta/mutare/assets/114711189/e527cea7-d711-4f49-a757-30b6fd1311a7)  

Click on file > import > merge and select the .max file that you saved before.  
![as](https://github.com/jessicanataliagta/mutare/assets/114711189/2c7b2b8b-b9f4-45ee-adbb-243f2c52f15b)  

Clcik on "all" then on "ok".  
![as](https://github.com/jessicanataliagta/mutare/assets/114711189/f5079c63-880f-47c3-8af6-497741377342)  

Click on the skin, then clik right mouse button and select "collapse all" on the skin modifier. Then add the skin modifier again and on "bones" re-add the bones back.  TIP: On the select bones window you can select all with "ctrl + a" then while holding "ctrl" you can uncheck the skindata and the container.  
![as](https://github.com/jessicanataliagta/mutare/assets/114711189/084ef94c-9033-4352-98f4-61f77902d6d7)  

On the scene explorer, while holding "CTRL", select the skin model and the SkinData.  
![as](https://github.com/jessicanataliagta/mutare/assets/114711189/b6acaa4e-5490-44eb-ac5c-768a26532ca8)  

On the utilities tab, click on "Import Skin Data From Mesh", click on "Match by Name" and hit "ok".  
![as](https://github.com/jessicanataliagta/mutare/assets/114711189/b897eabc-002d-4505-a8ab-ebecb06b5505)  

Now delete the SkinData object from the scene.  
![as](https://github.com/jessicanataliagta/mutare/assets/114711189/db8c1689-c06d-4d18-b477-ce42e4ef624b)

Now drag and drop the script "merge_gtav_ped_bone_2.ms" to the 3ds max window. 

Now open the script listener window. If there's any text inside, delete it. Drag and drop the script "copy_bones_position.ms" on the 3ds max, this will generate a list on the script listener window.  

Copy the list and paste on the "move_bones.ms" script.  Keep in mind to not copy the line with the name of the object model and that the last line should never end with the "," symbol.  
![as](https://github.com/jessicanataliagta/mutare/assets/114711189/a12ac8f3-190c-432c-af70-deba3cfcc43f)  

Now go to utilities tab, click on "Extract Skin Data to Mesh" again. Then hide it from the scene.  
![as](https://github.com/jessicanataliagta/mutare/assets/114711189/a5899ff5-0bbb-4627-939c-89986942c145)  

Now import your original gta skin and drag and drop your edited "move_bones.ms" script to the scene. This should distort the original gta skin.  
![as](https://github.com/jessicanataliagta/mutare/assets/114711189/bdde01b8-709b-4631-abfa-2e4b58e848f5)  

Select the original gta model, select "Editable Mesh" and select "Yes".  
![as](https://github.com/jessicanataliagta/mutare/assets/114711189/23f9e9f5-14c7-46fe-bc6e-ab3fe480c21d)  

Click on "Attach", move your mouse to the scene explorer, there, the mouse cursor will turn into some kind of cross. Select your new model from gta v. Then select "ok" on the window.  
![as](https://github.com/jessicanataliagta/mutare/assets/114711189/54c6c488-1ba8-47a5-a240-6407273da339)  

Select the triangle icon, then click on a part of the original gta model.  
![as](https://github.com/jessicanataliagta/mutare/assets/114711189/2de14001-af6a-440f-aa06-d91aaff3ccad)  

This will make a red selection on the area.  
On the bottom of the right menu, on "Material:" click on "Select ID", this will turn the original gta model totally red. Hit "delete" key on your keyboard. But keep in mind that some characters have more than one material, so if you can still see parts of the original gta model on the scene, click on it and do the process again to delete it.  
![as](https://github.com/jessicanataliagta/mutare/assets/114711189/b09420f9-27c6-4658-9b53-ad1e699cb244)  

Click on right mouse button on top of the skin modifier, then select "delete".  

![as](https://github.com/jessicanataliagta/mutare/assets/114711189/e80b5be9-fffd-4ad5-8357-e93bea87acb2)  

Select the GTA V skeleton and delete.  
![as](https://github.com/jessicanataliagta/mutare/assets/114711189/306fb992-11e6-408b-bdd4-e6ad758c21fe)  

Now on modifiers list, add the skin modifier again.  
![as](https://github.com/jessicanataliagta/mutare/assets/114711189/ebb0ef2c-13a1-462d-9b27-bdfa1fca2143)  

On the skin modifier, click on "Bones: Add", select all bones except for the Root bone.
To select you can hold shift on the first bone then left mouse click on the last bone. Or click ctrl + A to select everything and hold ctrl + left mouse click to unselect the Root bone. Click on "Select".  
![as](https://github.com/jessicanataliagta/mutare/assets/114711189/4d9a2ff4-492a-454e-8b4a-36244d1f3521)  

On scene explorer, hold "ctrl" keyboard key, click on the back to utilities tab, click on your skin model and the skindata to keep both of them selected at same time. Go back to utilities tab, then click on "Import Skin Data From Mesh".
![as](https://github.com/jessicanataliagta/mutare/assets/114711189/7687ea46-f284-4e2a-9e97-b383156c8450)  

This will open a new window. Click on "Match by Name" and select "Ok".  
![as](https://github.com/jessicanataliagta/mutare/assets/114711189/c9743f69-2067-4957-8dcb-93d1abb0a498)  

Now you can delete the SkinData from the scene explorer.  

On the scene explorer, select the root bone.  

![as](https://github.com/jessicanataliagta/mutare/assets/114711189/6c1d02d3-b143-4ac5-a27b-243e4a4fc799)  

Select "File" "Export" "Export". Give a file name, and in "Save as type" select "RenderWare model (*.dff). With the same export settings as bellow.  
![as](https://github.com/jessicanataliagta/mutare/assets/114711189/cad1fe29-8315-48c6-ba5b-09fda927bde9)  

Now import the textures to the .txd file and that's it, your character is ready.  

![as](https://github.com/jessicanataliagta/mutare/assets/114711189/99a7939d-2bb6-4a0b-9582-fa24a969d200)  
