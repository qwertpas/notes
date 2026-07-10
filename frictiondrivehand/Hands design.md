## Collocated driver board on knuckle

* If you have an output encoder anyway, make it slightly larger to fit the driver on it 
* Proof of concept: <https://github.com/qwertpas/pennyesc>

<!-- ![p1-1](Handsdesign_assets/img_001_01.png) -->
<img src="Handsdesign_assets/img_001_01.png" alt="drawing" height="400"/>


## Miniaturized archimedes reduction


<img src="Handsdesign_assets/img_001_02.png" alt="drawing" height="400"/>

***Left***: 1:5 spur to 1:22 archimedes (narrower)
***Right***: 1:100 archimedes (motor could be bigger) 


* Background:
    * <https://nickparker.co/understanding/archimedes-drive> 
    * [Youtube: Archimedes Drive: Zero Backlash Traction Drive Speed Reducer](https://www.youtube.com/watch?v=Uc-k3_9Ockc)
    * The hollow rollers are important for reducing stiffness, compared to something like roller differential reduction 
* Why archimedes drive might be a good fit:
    * ** No gear teeth ** means easy to miniaturize and prototype 
    * Tunable slipping torque (impact resistant)
    * If there is an output encoder, slip can be tracked *** High mechanical advantage (up to 1:100) in compact size, as small as ** **single stage planetary ** 
* Risks:
    * Determine tolerances so the planet rollers rotate about the same axis for both diameters when compressed, and roller compression force is about equal
    * Must match OD of input sun, ID of output, bearing OD on input shaft, ID of ground 
    * Idea to reduce risk: Use tapered rollers and preload axially using a spring on the input shaft relative to ground
        * <img src="Handsdesign_assets/img_002_01.png" alt="drawing" height="400"/>
        * Improves static friction probably
        * Allows for more tolerance on roller compression force balance between the bigger and smaller diameter surfaces since the roller can slide a little axially to balance forces
        * Easier to assemble
        * Harder to machine? 
        * Harder to determine gear ratio? 
        * Either use a tapered angle on the input shaft bearing or only have the bearing support a flat portion of the smaller diameter roller 
* More rollers creates more contact area, higher torque before slip 
* Fewer rollers allows for larger rollers which means higher gear ratio and lower possible stiffness 
* If need 1:100 ratio, maybe do a 1:5 using a spur to flip shaft direction then 1:20 using archimedes for a compact motor and gearbox side by side for human finger knuckle size actuator * Use shoe grip spray on the rollers when prototyping?
    * (sole grip) 
    * <img src="Handsdesign_assets/img_003_01.png" alt="drawing" height="200"/>
* Telescoping tubes on mcmaster?