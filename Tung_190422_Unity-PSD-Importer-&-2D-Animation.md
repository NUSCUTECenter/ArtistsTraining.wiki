You can find the packages in Windows/Package Manager. Remember to check "Show preview packages".   

![](https://i.ibb.co/WHrn0CQ/01.jpg)

The PSD Importer seems very buggy in 2019. In 2019.1, Unity occasionally crashes while importing a PSB file. In 2019.2 Beta, it shows some errors, and PSB files cannot be imported.  

![](https://i.ibb.co/DKVSxzv/02.jpg) 

After importing, in the Inspector, check the "Mosaic" box to import layers as individual sprites, and check "Character Rig" to enable rigging and animation.  

![](https://i.ibb.co/C6QKvPj/03.jpg) 

To go to the rigging screen, in Sprite Editor window, choose Skinning Editor.   

![](https://i.ibb.co/yF9YKYL/04.jpg)

Basic rigging steps:   
* Choose "Create Bone", then left click to create joints. Press Esc to exit upon finishing a joint chain. To create a joint that is parented to an existing joint, first click on the parent joint, then click anywhere to create the child joint.   

![](https://i.ibb.co/LrybrmH/05.jpg)

* After finishing creating the skeleton, choose "Auto Geometry", then in the bottom right corner choose "Generate For All Visibles" (check the "Weights" box to bind the sprites to the skeleton at the same time).   

![](https://i.ibb.co/H4pcRcN/06.jpg)

* Next step is edit bone influences. Double click a sprite to see the list of joints influencing it. Remove any joint that is not supposed to be there. You can also select a joint not in the list and add it in. Note that a newly added joint will have its weight defaulted to 0, so you will have to paint the weights in later.   

![](https://i.ibb.co/k2YfFmr/09.jpg)

* After making sure each sprite is influenced by the right bones, you can use "Weight Brush" or "Weight Slider" to refine the weight of each bone. Weight Brush works similarly to Maya's Paint Skin Weights tool, while in Weight Slider, you can select vertices and adjust the weights with sliders.   

![](https://i.ibb.co/8j0wkzx/07.jpg)   

![](https://i.ibb.co/jWVqZH7/08.jpg)

After these steps, you should have a fully rigged character ready for animation.