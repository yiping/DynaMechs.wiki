
## Known Issues for Current Uneven Terrain Model

The uneven terrain model is a mesh composed of many variously-oriented triangular patches. When a contact point travels across two patches which have different normals, a spike (either pointing up or down) in the contact force will be observed.  

For example, in the following demo, a box is dropped onto an uneven terrain (sinusoidal shaped slope, terrain nodes sampled from `cos(0.5*y)`). To simplify the problem, the box only has one contact point centered at the CoM (shown by the red sphere inside the box). The environment parameters are as follows:

* Ground_Planar_Spring_Constant :         75000
* Ground_Normal_Spring_Constant	:        75000
* Ground_Planar_Damper_Constant	:        547
* Ground_Normal_Damper_Constant	:        2000
* Ground_Static_Friction_Coeff :         0.16
* Ground_Kinetic_Friction_Coeff :        0.15 

And assuming we use `dmDynamicContactModel`. Since the friction coefficient is small, the box will start sliding down the slope (going towards the `+X` direction)

![uneven terrain example](https://github.com/yiping/image-repo/blob/master/uneven_sliding.png?raw=true)