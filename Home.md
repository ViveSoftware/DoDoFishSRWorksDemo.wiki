# Purpose
This project use SRworks SDK to demonstrate 3 AR games, developer can save time by learning from this demo to make AR illusion and interaction.

# Category
### There are 3 categories for coding structure.
![123test]([[[[https://github.com/DoDoFishSRWorksDemo/master/wikiimage/AR_render_flow20190215.png|alt=octocat]])
![category](/uploads/6f7cd54760f2c6e7dfb6e6f3fb669c81/category.jpg)
1.  __GameManager__: handle the game state & logic.
>  
![gamestate](/uploads/a83d8f799800af96403c3c94e16b551d/gamestate.jpg)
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
![openDoor](/uploads/14fdce55f365597a3deeb730f6def70f/openDoor.jpg)
>
Please refer the relative code.
![OpenDoorShader](/uploads/a82eb6111065df61c2c2a59b9d6c3e29/OpenDoorShader.jpg)

# Advance render
SRWorks is good for camera and real world reconstruction, but there are not enough functions for user to render AR effects (lighting, culling shadow), so, I made an additional render system to improve AR visualization quality.
The AR effects only need a depth map, which is render scanned real object once time per frame, and calculate in post processing, I think it’s only cost slightly resource on GPU.
>![advancerender](/uploads/ccfeded0287b8b6e3115247266e8baf4/advancerender.jpg)

1. __VR/Real soft edge culling__:
When scanning real environment to 3D mesh, there are always produce unsmooth edge not so fit real objects, causes real object over culling the VR object, so I create an adjustable soft edge map to fading culling the VR/Real.>  
![softculling](/uploads/99cee7a8d7c04ace6e235a6aa45b7488/softculling.jpg)

1. __Shadows on real object__:
There already a simple shadow method provides in SRWorks, It calling the unity’s shader function SHADOW_ATTENUATION to get the shadow intensity, but the shadow perform is not good, and not easy fine tune individually, so, I made a shadow system to render virtual object’s shadow and control how quality to render on scanned real objects.
>
>![shadow1](/uploads/ee5bb11e1a67a994e1dc5aa8f4b0ee99/shadow1.jpg)
>
>We can fine tune parameter to make approximately ambient occlusion on real object
>
>![shadow2](/uploads/b99280e7ae7f08f88c588b8e45091cd4/shadow2.jpg)
>
>More intensity on floor, not intensity while leaving floor, shadow can improve the feeling of object is really on the floor.

1. __Point & Spot lights on real object__: 
There doesn’t a function is easy to call for lighting in unity shader (SRWorks only provides simple shadow calculation), so I made a simple deferred lighting system to light up the real objects, It will break the unity’s lighting limitation (unlimited light amount) and can adjust lighting parameter only for MR visualization, thus unity lights can interact with VR & Real object.
>
![lighting](/uploads/d95aa274a545e60816b9546cbe7b308b/lighting.jpg)

1. __Render flow__
![AR_render_flow20190215](/uploads/03a66652a71de86ca3d124c153f5aa9c/AR_render_flow20190215.png)# 