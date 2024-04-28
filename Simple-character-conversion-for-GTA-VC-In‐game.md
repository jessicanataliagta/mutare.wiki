Import the auto rig model on 3DS Max.  
![image](https://github.com/jessicanataliagta/mutare/assets/114711189/8eae1d18-f3d3-4869-93c3-816bf465854c)  

Drag and drop the "rename_bones_mixamo_gtavc_ingame.ms" to inside 3ds max.  
This renames the Mixamo bones to gta names.  
![1](https://github.com/jessicanataliagta/mutare/assets/114711189/d5e45838-1c51-4f5a-af19-221cc7a36b58)

Drag and drop "Skin_ReplaceWeights2.ms" to inside 3ds max.  
Check the box "Remove Bone From Skin Modifier?". Click on "Pick Object" then select your skin. This will enable the bones list. On "Remove This Bone:" select "Spine2" and on "Give Weights to this Bone: select "Spine1".  
![1](https://github.com/jessicanataliagta/mutare/assets/114711189/072cfd67-4fd5-4eea-98cf-3ecf9c83eaf7)  

 
On 3DS Max, select "Scripting" then go to "MAXScript Listener", this will open a text window. If there's any text on there, remove.  
![1](https://github.com/jessicanataliagta/mutare/assets/114711189/bce54e6a-bcba-41de-95eb-e464909bfaec)  

Drag and drop "copy_bones_position.ms" to inside 3ds max. This will show a list of the postion of all objects on the scene. Select everything except the 3D Model name and the " character at end.  
![1](https://github.com/jessicanataliagta/mutare/assets/114711189/2435e14d-4aac-4cf1-802e-4a7bce650bbc)  

Open move_bones.ms on a text editor (I recomend Notepad++), and paste your list on it then save.  
![1](https://github.com/jessicanataliagta/mutare/assets/114711189/af17dea4-e454-4a34-9184-dad0d88b0d79)  
Duplicate the line "Pelvis".  
![image](https://github.com/jessicanataliagta/mutare/assets/114711189/add8bdbe-ed31-49f1-b49b-3ad492b7bead)  
Rename it to "Root" (Note that root has no space in front of the name).
![image](https://github.com/jessicanataliagta/mutare/assets/114711189/d683d524-fc1d-40bb-9fc0-0bfe9fd10ac0)  

Select your character, go to utilities, select "More" and select "SkinUtilities" and select "Ok".  
![1](https://github.com/jessicanataliagta/mutare/assets/114711189/be8f18d6-27e6-4c88-aa32-76743891fb45)  

This will open a new option, select "Extract Skin Data To Mesh"  
![1](https://github.com/jessicanataliagta/mutare/assets/114711189/a0725a64-a8fb-4eb3-ba33-ff67381b4759)  

This will create a 3D copy of your model, with a solid color. Hide it on the scene explorer.  
Click on your model, right mouse click on Skin modifier and select "Collapse all".  
![1](https://github.com/jessicanataliagta/mutare/assets/114711189/728725b3-71e8-462f-b914-e64b0482bf2f)

You can now select the character bones on the scene explorer and delete.  

Now import the original gta skin that you want to replace.  
![1](https://github.com/jessicanataliagta/mutare/assets/114711189/80a17720-9643-4354-9261-392c21bc6287)


Drag and drop "move_bones.ms" to inside 3ds max. This will distort the original gta model, but it's normal.  
Select the original gta model, select "Editable Mesh" and select "Yes".  
![1](https://github.com/jessicanataliagta/mutare/assets/114711189/6e472d0e-6926-40be-b79c-8b98346beae3)  

Click on "Attach", move your mouse to the scene explorer, there, the mouse cursor will turn into some kind of cross. Select your new model from Mixamo. Then select "ok" on the window.  
![1](https://github.com/jessicanataliagta/mutare/assets/114711189/fd304e72-4d63-4eb5-97b6-39ebd1d8ef94)  

Select the triangle icon, then click on a part of the gta model.  
![1](https://github.com/jessicanataliagta/mutare/assets/114711189/8e875c19-8a40-4f28-83c4-0dbdc7042d3a)  

This will make a red selection on the area.  
![1](https://github.com/jessicanataliagta/mutare/assets/114711189/37e63a12-b15d-4133-8bb1-6b905efcbac6)  

On the bottom of the right menu, on "Material:" click on "Select ID", this will turn the original gta model totally red. Hit "delete" key on your keyboard. But keep in mind that some characters have more than one material, so if you can still see parts of the original gta model on the scene, click on it and do the process again to delete it.  
![1](https://github.com/jessicanataliagta/mutare/assets/114711189/4a2d45b8-c46a-4844-9fa7-dfca729d2dd9)  

Click on right mouse button on top of the skin modifier, then select "delete".  
![1](https://github.com/jessicanataliagta/mutare/assets/114711189/47706e1c-14d1-4ed2-96e8-b8341f12b834)

Now on modifiers list, add the skin modifier again.  
![1](https://github.com/jessicanataliagta/mutare/assets/114711189/487f03d1-87ea-4c42-9e3d-41cc92295a85)  
![1](https://github.com/jessicanataliagta/mutare/assets/114711189/0e19d28e-c90a-48e3-82a2-1ce77961fe08)  

On the skin modifier, click on "Bones: Add", select all bones except for the Root bone.  
To select you can hold shift on the first bone then left mouse click on the last bone. Or click ctrl + A to select everything and hold ctrl + left mouse click to unselect the Root bone. Click on "Select".  
![1](https://github.com/jessicanataliagta/mutare/assets/114711189/7c220ad2-947a-4e6d-a537-90e9b1b22812)  

On scene explorer, hold "ctrl" keyboard key, click on the  back to utilities tab, click on your skin model and the skindata to keep both of them selected at same time. Go back to utilities tab, then click on "Import Skin Data From Mesh".  
![1](https://github.com/jessicanataliagta/mutare/assets/114711189/9bf4c4b0-28d4-4961-baea-995b6149b80d)  

This will open a new window. Click on "Match by Name" and select "Ok".  
![1](https://github.com/jessicanataliagta/mutare/assets/114711189/ba37034e-0ced-4505-bb6e-d2cbdf429e8b)  

Now you can delete the SkinData from the scene explorer.  
It seems that for pedestrians the bones  "L Toe0" and "R Toe0" causes the distortion bellow on the feet.  
![1](https://github.com/jessicanataliagta/mutare/assets/114711189/c43ef51c-a367-4225-9095-de866575efa1)  

This seems to be caused because the original game "disables" both bones by using a very low weight paint on their vertices.  
So to solve this problem, let's go back to the skin modifier, and remove the  "L Toe0" and "R Toe0" bones from the list. This erase the weight paint from that vertices.  
![1](https://github.com/jessicanataliagta/mutare/assets/114711189/9dc5baa7-d264-4340-99ac-f5d35d7610ec)  

Now click on "Bones: Add", holding "Ctrl" give a left mouse click to select  again both "L Toe0" and "R Toe0". The skin works in the game if even if the bones are not in the list, but I think it's better to add them back to avoid possible yet unknown issues.  
![1](https://github.com/jessicanataliagta/mutare/assets/114711189/c46036e2-697f-415e-9d1c-87b2053147e1)  

On the scene explorer, select the root bone.  
![1](https://github.com/jessicanataliagta/mutare/assets/114711189/c7f264c2-3728-4a20-bac6-bb2a62b6699f)  

Select "File" "Export" "Export".  
![1](https://github.com/jessicanataliagta/mutare/assets/114711189/db926539-c87b-41ac-8508-95e4aabb77cd)  

Give a file name, and in "Save as type" select "RenderWare model (*.dff)  
![1](https://github.com/jessicanataliagta/mutare/assets/114711189/b995b05c-28a5-4ea4-9e5d-2f83ad3e735f)  

With the same export settings as bellow, go to the "File Version" and select your game.  
![1](https://github.com/jessicanataliagta/mutare/assets/114711189/12d38ad0-e6cb-4903-8e00-60b3e6e9ff58)  

Now import the textures to the .txd file and  that's it, your character is ready.  
Tips: The game does not have a skin selector mod, but you can play with your skin if you rename it to "player.dff'' and "player.txd" even if it was made using a pedestrian model as a base instead of Tommy.  
The skin will look better if you use the mod "Awesome IFP Vice City Edition".  
