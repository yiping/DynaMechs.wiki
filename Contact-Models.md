Two contact models are provided in `DynaMechs`:

*  `dmContactModel`

*  `dmDynamicContactModel`

The two models are very similar. The major difference lies in the treatment of sliding: `dmContactModel` resets the **ankle point** (zeros present tangential spring deformation) once it detects the total tangential contact force is outside the friction cone; while `dmDynamicContactModel` keeps track of the tangential spring deformation (which is integrated as a first-order system during simulation) at all time. 

`dmContactModel`'s treatment of sliding **will** results in high-frequency oscillations in tangential contact force (at least for a while) once the contact point turns from sticking into sliding. 

***
Here we compare the two different contact models through the following test case:

A box of 10kg (assuming weight evenly distributed) is dropped on the floor. Then an external force (always pointing `+X` direction) is applied to the CoM of the box. The magnitude of the external force is manually increased over time. The resultant tangential ground contact force to the box is observed for both models. Note in the test, the ground parameters are:

* Ground_Planar_Spring_Constant :         75000
* Ground_Normal_Spring_Constant	:        75000
* Ground_Planar_Damper_Constant	:        547
* Ground_Normal_Damper_Constant	:        2000
* Ground_Static_Friction_Coeff :         0.9
* Ground_Kinetic_Friction_Coeff :        0.86


![test case](https://github.com/yiping/image-repo/blob/master/contact_test.png?raw=true)

***
Results for `dmContactModel`
![dmContactModel](https://github.com/yiping/image-repo/blob/master/dmContactModel.png?raw=true)

***
Results for `dmDynamicContactModel`
![dmDynamicContactModel](https://github.com/yiping/image-repo/blob/master/dmDynamiContactModel.png?raw=true)

***
### Demo: A disc rolling down a slope

![disc rolling downhill](https://github.com/yiping/image-repo/blob/master/disc_demo.png?raw=true)

The video can be found [here](http://www2.ece.ohio-state.edu/~liuy/disc_rolling_downhill.ogv). **Note:** The disc is modeled as a thin cylinder (radius: 0.3m, thickness: 0.04m, weight: 4kg). Each disc surface (top and bottom) has 16 contact points distributed evenly on the circumference. (32 contact points in total). In the video the graphics is updated every 30 integration steps.  