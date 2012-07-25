## Known Issues for Current Uneven Terrain Model

The uneven terrain model is a mesh composed of many variously-oriented triangular patches. When a contact point travels across two patches which have different normals, a spike (either pointing up or down) in the contact force will be observed.  

For example, in the following demo, a box (10kg) is dropped onto an uneven terrain (sinusoidal shaped slope, terrain nodes sampled from `cos(0.5*y)`). To simplify the problem, the box only has one contact point centered at the CoM (shown by the red sphere inside the box). The environment parameters are as follows:

* Ground_Planar_Spring_Constant :         75000
* Ground_Normal_Spring_Constant	:        75000
* Ground_Planar_Damper_Constant	:        547
* Ground_Normal_Damper_Constant	:        2000
* Ground_Static_Friction_Coeff :         0.16
* Ground_Kinetic_Friction_Coeff :        0.15 

And assume that we use `dmDynamicContactModel`. Since the friction coefficient is small, the box will automatically start sliding down the slope (moving towards the `+X` direction)

***

A **video clip** of the demo can be found [here](http://www2.ece.ohio-state.edu/~liuy/uneven_terrain_contact_force_spikes.ogv). **Note** in the video, the graphics (like rendering of the red contact force arrow) is synchronized with dynamic simulation and is updated every 4 integration steps, so that we don't miss any high frequency changes in the contact force. 



![uneven terrain example](https://github.com/yiping/image-repo/blob/master/uneven_sliding.png?raw=true)

***

The spikes in normal and tangential contact forces while sliding down the slope is shown in the figures below. **Note** the box (or the single contact point) is sliding all the time. **Also note** both the normal and contact force curves are plotted in the local terrain patch coordinate system. 

![uneven terrain example](https://github.com/yiping/image-repo/blob/master/force_spikes.png?raw=true)

* The red curve in the figure above is the total tangential contact force, the green one is the tangential contact force due to damping.


***

The spikes in the normal contact force (while contact point crosses terrain patch borders) is **due to** the change in the normal penetration and normal velocity, as shown in the figures below. Although the spikes in normal penetration and velocity are actually very small (neighboring patches have close ground normals), the large ground spring and damping coefficients will make the changes in the resultant contact forces significant.
  
![uneven terrain example](https://github.com/yiping/image-repo/blob/master/penetration_vel_spikes.png?raw=true)



