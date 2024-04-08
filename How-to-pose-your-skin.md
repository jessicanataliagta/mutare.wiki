First of all, you need to pose and adjust the scale of the new model to fit the size and position from the original game model that you want to replace. 
 
To pose your character, it will be necessary that the character already have a skin rig, so you can move the bones to match the positions of the model that you want to replace. If your model do not have a skin rig, you can make a temporary rig on mixamo just for adjust pose and scale. Keep in mind that you need to do a new auto rig after adjusting the pose and scale, because rigs usually breaks when position and scale is changed.  

Usually, the model that you are going to convert probably will already have a skin rig  

In this exemple I will pose my model to fit a character from GTA Vice City  

Open your new character model on 3DS Max  

Open the character from the game that you want to replace, the scene will be like this. In most cases, the scales, position and characters pose will be different, we need to adjust that.  

![1](https://github.com/jessicanataliagta/mutare/assets/114711189/2512fd03-d6c1-4769-9241-f734716c1ab5)

Open the Scene explorer:  
![1](https://github.com/jessicanataliagta/mutare/assets/114711189/9943afc4-aa4c-41d2-b0fe-1587f5af7631)

Select the original model from the game, and click on the "eye" icon on the scene explorer in order to hide it.  
![1](https://github.com/jessicanataliagta/mutare/assets/114711189/d2cf6f81-3934-41ed-85ec-7f5256f91fa8)  
Select the skeleton (not the model) of the new character.  
![1](https://github.com/jessicanataliagta/mutare/assets/114711189/4515fdae-81aa-4339-b92f-a2418c992c9b)  
What is wrong in this case? the rotation, the scale, and the pose. So let's fix that.  
To fix the rotation give a right mouse click, then click on the square window on the Rotate option.  
![1](https://github.com/jessicanataliagta/mutare/assets/114711189/1aa820eb-b1c9-4622-a8a4-0223cd06716b)  
This open a window where I was able to fix the rotation by putting 90,0 on X. Keep in mind that while rotating you should allways use 360 degree rotation entire numbers like 90, 180 to make a full rotation, otherwise the character rotation will have a small inclination.  
![1](https://github.com/jessicanataliagta/mutare/assets/114711189/cbd76ec2-dd2d-47c5-b953-b5057271cced)  
To fix the scale it's better to unhide the original character 3D model, then with the skeleton of the new character still select, click right mouse click and select the square window.  
![1](https://github.com/jessicanataliagta/mutare/assets/114711189/b5e226af-7eb1-4de9-88cc-812e20a8550b)  
On Offset:World, put a number  to increase the size. By default is 100,0 so I will increase. But if my new model was bigger than the original game model, then I would need to do the inverse, decrease this number.  
![1](https://github.com/jessicanataliagta/mutare/assets/114711189/f80377f6-cfeb-4523-9372-1bbb894f1ef2)  
In this case I replaced 100,0 to 1000,0 and then the scale looks fine. And usually works like this, with fixed numbers. 100,0 to 1000,0 or 5000,0 or 10000,0 would fix to the right scale. (and 100,0 to 50,0 or 10,0 to decrease).  
![1](https://github.com/jessicanataliagta/mutare/assets/114711189/79317752-480f-4604-b8e8-b00433e4aacc)  
As you see on the image above, the model position is different, so let's fix it. With right mouse click, click on the square window on Move.  
![1](https://github.com/jessicanataliagta/mutare/assets/114711189/baf09710-80a4-4319-81e8-e089bc1f09e0)  
Clicking with the arrows, tweak the position on X Y Z.  
![1](https://github.com/jessicanataliagta/mutare/assets/114711189/d745aad4-fa83-49f8-93b0-078ce695a5ef)  
Now with the position and scale fixed, we need to fix the pose.  
![1](https://github.com/jessicanataliagta/mutare/assets/114711189/58b03437-681b-431b-b776-97c021771552)  
You will need to keep hiding and unhiding both characters models in order to see the bones.  
![1](https://github.com/jessicanataliagta/mutare/assets/114711189/c94cef50-088b-41ca-959f-c79ccf3ae857)  
Go around rotating the bones until your new model matchs the position of your game model.
When rotating the bones, is usually good to use the rotate box and keep the same value of rotation on both sides, this will keep the symmetry of the model intact. On this case I used Y -35,0 on the right and Y 35,0 on the left.  
![1](https://github.com/jessicanataliagta/mutare/assets/114711189/c4930378-c1f6-4aac-981b-77a828adf9aa)  
Now my new model matches properly the rotation, position and pose of the original game model that I want to replace.  
![1](https://github.com/jessicanataliagta/mutare/assets/114711189/b7794ecc-2640-4916-bd29-58620edb14e4)  
To finish it, delete the original game model and skeleton (by selecting both of them on the scene explorer and hit delete button on keyboard).  
Then click on your new model, go the the modifier list, click right button mouse on the Skin modifier and select Collapse All.  
![1](https://github.com/jessicanataliagta/mutare/assets/114711189/a008f3be-daf6-457d-b0d5-c986b8e910cb)  
Select Yes.  
![1](https://github.com/jessicanataliagta/mutare/assets/114711189/4a5b14e4-e216-4287-89a5-2eee342ad915)  
Select and delete the original bone of your skin. Then select "Reet Xform", "Reset Selected"  
![1](https://github.com/jessicanataliagta/mutare/assets/114711189/5472b35a-ec2a-4d56-bea3-961acfb713d2)  
And give a collpse all to the xform modifier.  
![1](https://github.com/jessicanataliagta/mutare/assets/114711189/ed05ffee-5091-4ee9-833d-2a1ffea50aee)  
Now we have a model properly adapted to be used on auto rig.  
![1](https://github.com/jessicanataliagta/mutare/assets/114711189/25e57edc-24e5-4a24-b24b-3dd8545537d9)  







