Welcome to the VPForce_FFB_Joystick_Plywood wiki! I'll add any FAQ's here as well as notes that I learned when I built all of this.

Initial set of notes to be better organized in the future. 
1. This is not a complete set step-by-step instructions. You'll need to "figure it out" for many things.
2. These files were made on my machines and may unknowingly be tuned to the tolerances of those machines. Please don't use the expensive filament or pay for laser-cutting before you test out to make sure that the dimensions you expect are the dimensions you get.
3D Printing Notes
* I used an Ender 3 with upgraded hot end to print high-temp materials, I used both Prusamint PC-Blend Carbon Fiber filled filament and CF-Filled PETG. The PC-Blend from Prusa came out cleaner, but once you get past the stringing the CF-PETG printed beautifully and has proven to be very strong, warp free, and stable over time. At 1/2 the price of PC-Blend it's proven to be a good option.
* Be sure to use an abrasive resistant nozzle when printing CF-Filled filament. I use the Diamondback Diamond tip nozzles with excellent results. 
* Note orientations and print settings for parts here:
Pillow Blocks - Lay flat and use supports that don't get near the outer diameter bearing cut-out. Keeping that outer diameter as clean as possible is critical. Add a little too much elephant foot compensation. Nail you extruder calibration, else these will drive you mad when you press the bearing in and crack the block in half. 

Pulleys - All my Pulleys should be printed with the boss pointing up and the countersink for the bolts facing down. They CAD is designed with built in support in the form of bridging supports, so you shouldn't need to use support for any pulley in this design.

Core: I printed it with the bearing inserts on the z-axis so that the circle diameter isn't affected by the layer height.

Stick/Gimbal I split the Thrustmaster version in half and used 3 4mm carbon fiber rods to join the halves. This ended up very strong.

Main Arms. I printed these as you'd expect but added extra perimeters (4 or 5) since all the force of the gears goes through the arms. I used 0.16mm layer height to get good round bearing surfaces. 50%+ infill for final "this will work" print.

Laser Cutting Notes:
Pass Speed for Creality 10W laser, air assist, focus.
Wood Type
Careful with Glue.
Areas for improvement: threaded inserts?
Paint
Screws / pilot holes.
Test cuts before wasting time and material.
Material Sources / Lightburn files.

Pulley Notes:
Mabo1972's version of this says it has a 70t belt. It does not. It's actually a 60T belt.
I wanted a different gear design to:
1. Improve resolution of the encoder on the motor.
2. Improve torque available at the stick. 
3. Not have to buy very specific belt lengths, and have to wait 2 weeks while they arrived from China.
4. The ability to try new gear designs and see what was optimal.
5. Eliminate my worry about having to install a belt tensioning system of which all I have seen have been janky.

The current version of the design uses 3GT -3mm pitch belts as those seem to come close to the "stock" HTD5 - 5mm pitch belts that the "real" Rhino has.
Since the stick only has about +/- 20 degrees of travel there is no need for a continuous belt. To that end my pulley designs use a belt clamping mechanism to lock the belts in place and also unlock them if modifications need to be made.

To install the open ended belt. Lock one side in place by fully pressing it into the entire belt channel. Wrap the belt around the motor pinion and back to the pulley. Measure out what looks like length and cut the belt 2 teeth short so that each end can have at least one open tooth. Stretch the belt around its course and press it into the unused channel. Then use the screw / clamp to lock it in place. It's likely that pressing the belt into the fixed channel is not needed and that just the screw / clamp is sufficient to hold things in place. So if you're belt is too short or too hard to press into the channel you can give that a try.

The gear ratio on the pitch axis is 8:1. This is an optimal gear ratio because it gives almost exactly 1 full turn of the motor during the full extent of the travel of the pitch axis giving full resolution of the encoder. 8:1 seems good from a power and speed perspective as well. 
The reduced distance and more compact dimensions of the roll axis mean that a smaller gear ratio maxes out the capability of the roll axis. I used a 96T gear that still allows engagement on the motor pulley but gives a 6:1 gear ratio, up from 5 in Mabo1972's design. Both axis' use the belt clamp method for securing the open ended belt.

Testing is ongoing to see if the more commong HTD-3mm pitch belts will also work well. Will update this repo if it does. 

 