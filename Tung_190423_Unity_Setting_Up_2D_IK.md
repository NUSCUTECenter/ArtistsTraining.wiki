Steps to set up 2D IK:   
* Add an **IK Manager 2D** component to the character's master game object.   

![](https://i.ibb.co/98JyXQ9/01.jpg)

* Add a CCD chain solver to the **IK Manager 2D** component. Here I will create IK solver for the right arm holding the sword.   

![](https://i.ibb.co/n1hyY5Z/02.jpg)

* After the solver is created, select the right hand joint and create a child object. Move it to the tip of the bone. This will be the position of the target.  

![](https://i.ibb.co/8YVf32p/03.jpg)

* Select the solver. Drag and drop the target object you just created in the right hand joint to the **Effector** field. Drag the **Chain Length** slider to adjust the number of bones affected. Affected bone will turn yellow. Once you are satisfied, click **Create Target**.   

![](https://i.ibb.co/yV0Tp3m/04.jpg)

* All the affected bone will turn green, and a circle gizmo will appear at the position of the target game object. You can drag this gizmo around to animate your character.   

![](https://i.ibb.co/9NMzCdw/05.jpg)   

You can also set up the IK so it affect even the spine instead of just the arm. Here I set up the character with only 1 spine bone so I cannot do that, but if your skeleton have multiple spine bones, you can increase the **Chain Length** so that one or more spine bones are included. This way when you move the IK target, instead of just the arm, the character's upper body will also reach over, resulting in more believable movements.