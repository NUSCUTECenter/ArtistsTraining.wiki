## Study Aim:
* To find a pipeline that can capture local environment as a skybox in Unity.

## Hardware/Software Used for Testing:
* Ricoh Theta S (360 Camera)
* Unity

## Study Findings:
* Achieved objective of converting Theta 360 image into Unity as a skybox
* Pipeline is very straightforward and simple.
* Can invest in a higher resolution model of Theta or other 360 cameras to achieve a sharper skybox environment.

## Steps:
* Had access to a shot created by Theta S, which is a JPEG file.
* Imported JPEG file into Unity and tweaked texture settings as below:

* Created a material using Skybox/Cubemap shader
* Assigned JPEG into material.
* Assigned material into scene settings as scene skybox.

