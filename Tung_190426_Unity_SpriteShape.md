Tutorials on setting up Sprite Shape:   

[https://youtu.be/wumwrMori1Y](https://youtu.be/wumwrMori1Y)   

[https://youtu.be/IaC_cHz2RZg](https://youtu.be/IaC_cHz2RZg)   

[https://youtu.be/LglxmUmWB7c](https://youtu.be/LglxmUmWB7c)   

Some tips on using Sprite Shape:   

* To quickly create a Sprite Shape, just drag and drop the Sprite Shape profile you created into the scene, and the Sprite Shape will be created with the correct setting. A Sprite Shape created by selecting **GameObject/2D Object/Sprite Shape** will be close-ended and square by default. This is inconvenient when you want to use other types of Sprite Shape.   

* When preparing sprites for Sprite Shape, create them with the same thickness. This will make it easier for the sprites to tile seamlessly. Later if you want to change the thickness of a section, you can select the point at that section, and change the **Height** value. This is very useful when using Sprite Shape for organic stuffs like tree branches.

* If you enable "Use sprite borders", all the points in the middle of your Sprite Shape have to be in mirror tangent mode for the sprite to tile properly. If you use other modes, the engine will determine that the point is an end point, and the bookends will be show in the middle of your shape.   

![](https://i.ibb.co/rZ1QzKz/01.png)

* To have an abrupt change in angle but still maintain the continuity of the shape, it is better to use 2 Sprite Shapes, and connecting them with a joint sprite where the angle changes.   

![](https://i.ibb.co/Lh2gJ3S/02.png)