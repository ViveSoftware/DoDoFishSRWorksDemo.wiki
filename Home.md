# Purpose
This project use SRworks SDK to demonstrate 3 AR games, developer can save time by learning from this demo to make AR illusion and interaction.

# Category
### There are 3 categories for coding structure.
![category](https://github.com/ViveSoftware/DoDoFishSRWorksDemo/blob/master/wikiimage/category.jpg)
1.  __GameManager__: handle the game state & logic.
>  
![gamestate](https://github.com/ViveSoftware/DoDoFishSRWorksDemo/blob/master/wikiimage/gamestate.jpg)
1. __ARRender__: handle the render works.
1. __ReconstructManager__: handle the SRWorks reconstruct operation.

# Subject code
Interaction and vision quality is important for AR experience, we use SRWorks SDK to scan real world and mix virtual/real object to perform AR illusions.
* __Open door shader__ : create an open door illusion from real wall.
* __Reconstruct__ : __Static__: scanning and reconstruct static real world. __Dynamic__: reconstruct dynamic object realtime(e.g. user's hand).
* __Culling__ : make reasonable culling between the real/virtual object.
* __Shadow__ : the virtual model can cast shadow on real world object
* __Lighting__ : the virtual (spot/point)light can illuminate real world object

# AR open door
Open a door from real wall is shader trick, that we record the virtual door's world matrix before open(rotate/move), and use the recorded constant world matrix to sample real camera's image on the door, thus, door can rotate with wall's texture, and there is a board open on the wall.  
![openDoor](https://github.com/ViveSoftware/DoDoFishSRWorksDemo/blob/master/wikiimage/openDoor.jpg)

Please refer the relative code.   
![OpenDoorShader](https://github.com/ViveSoftware/DoDoFishSRWorksDemo/blob/master/wikiimage/OpenDoorShader.jpg)

# Advance render
SRWorks is good for camera and real world reconstruction, but there are not enough functions for user to render AR effects (lighting, culling shadow), so, I made an additional render system to improve AR visualization quality.
The AR effects only need a depth map, which is render scanned real object once time per frame, and calculate in post processing, I think it’s only cost slightly resource on GPU.   
>![advancerender](https://github.com/ViveSoftware/DoDoFishSRWorksDemo/blob/master/wikiimage/advancerender.jpg)

1. __VR/Real soft edge culling__:
When scanning real environment to 3D mesh, there are always produce unsmooth edge not so fit real objects, causes real object over culling the VR object, so I create an adjustable soft edge map to fading culling the VR/Real.>  
![softculling](https://github.com/ViveSoftware/DoDoFishSRWorksDemo/blob/master/wikiimage/softculling.jpg)

1. __Shadows on real object__:
There already a simple shadow method provides in SRWorks, It calling the unity’s shader function SHADOW_ATTENUATION to get the shadow intensity, but the shadow perform is not good, and not easy fine tune individually, so, I made a shadow system to render virtual object’s shadow and control how quality to render on scanned real objects.   
_    
![shadow1](https://github.com/ViveSoftware/DoDoFishSRWorksDemo/blob/master/wikiimage/shadow1.jpg)  
We can fine tune parameter to make approximately ambient occlusion on real object    
_     
_    
![shadow2](https://github.com/ViveSoftware/DoDoFishSRWorksDemo/blob/master/wikiimage/shadow2.jpg)  
Add intensity while closing floor, less intensity while leaving floor, shadow can improve the feeling of object is really on the floor.

1. __Point & Spot lights on real object__: 
There doesn’t a function is easy to call for lighting in unity shader (SRWorks only provides simple shadow calculation), so I made a simple deferred lighting system to light up the real objects, It will break the unity’s lighting limitation (unlimited light amount) and can adjust lighting parameter only for MR visualization, thus unity lights can interact with VR & Real object.          
![lighting](https://github.com/ViveSoftware/DoDoFishSRWorksDemo/blob/master/wikiimage/lighting.jpg)

1. __Render flow__
![AR_render_flow20190215](https://github.com/ViveSoftware/DoDoFishSRWorksDemo/blob/master/wikiimage/AR_render_flow20190215.png)# 