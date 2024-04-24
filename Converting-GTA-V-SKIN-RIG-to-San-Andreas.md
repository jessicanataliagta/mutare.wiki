NOTE: This documentation is made to convert pedestrians from GTA V to GTA SA pedestrian. GTA V player and cutscene models might have different bones, so they will need specific scripts, I will make the scripts later. I belive that the entire process will remain the same.
-
Install [openiv](https://openiv.com)  
Download blender and install the scripts: [blender_io_GTA5Ped](https://github.com/lucasvinbr/blender_io_GTA5Ped) (Sollumz does not work for this) and  [DragonFF](https://github.com/Parik27/DragonFF)  


Export your ped model using open IV
![as](https://github.com/jessicanataliagta/mutare/assets/114711189/c152ea45-3007-406e-a803-8265dbd96d77)  
Note: it seems that not all skins are located in "D:\GTAV\x64e.rpf", some of them seems to be located in update/dlc .rpf files, so you will need to look by your own. Maybe RPF Explorer from CodeWalker might help you find it, since it has a global search by name. You can see the peds names on sites like [this one](https://forge.plebmasters.de/peds).  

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

In "Layout" tab, select the body parts, then textures to the body parts. Unfortunately the import script does not import textured models so we need to add textures manually. A weird thing is that in this importer, the materials don't even have materials ID, so if a body part has more than one texture I don't know how to assign texture
![as](https://github.com/jessicanataliagta/mutare/assets/114711189/a1e50a0e-1c41-4ff0-be62-a2dd3ec43619)  


tutorial still in progress  
