Depth Map stage of meshroom process fails due to non-cuda-enabled graphics card.
To bypass depth map error, delete these 3 nodes:
1. PrepareDenseScene
2. DepthMap
3. DepthMapFilter
Then, wire the output from StructureFromMotion to the input of Meshing.

When meshroom process has completed, remember to press Load Model button to view the calculated mesh.
