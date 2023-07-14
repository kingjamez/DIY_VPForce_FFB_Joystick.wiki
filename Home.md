#Welcome to the DIY VPForce FFB Joystick WIKI.
 
##I'll add any FAQ's here as well as notes that I learned when I built all of this.

Initial set of notes to be better organized in the future. 
1. This is not a complete set step-by-step instructions. You'll need to "figure it out" for many things.
2. These files were made on my machines and may unknowingly be tuned to the tolerances of those machines. Please don't use the expensive filament or pay for laser-cutting before you test out to make sure that the dimensions you expect are the dimensions you get.
3D Printing Notes
* I used an Ender 3 with upgraded hot end to print high-temp materials.
* Lots of filaments will work but some are better than others. Look for a filament that has the following properties:
1. No creep. There are a lot of forces put on the 3D printed parts. They need to retain their shape over time so that they do not get loose in the bearings.
2. High layer adhesion. These parts are by design going to be put under a lot of stress. Often torqued until the high power servo motor gives up. Strong prints are essential.
3. Warp free. Many parts are aligned with bearings when the gimbal is assembled. It's critical that all the parts are warp free so that all of the gimbal axis movements are true.
4. Dimensionally accurate. Press fit bearings and threads make nailing the tolerances essential. Do not start printing until you are sure you printer is well calibrated.

I tried many filaments: Nylon, CoPa, PLA, PLA+,CF-PLA, PETG, CF-PETG, PET, CF-PET, PC-Blend, CF-PC-Blend, ABS, and ASA. 

My personal preference is Prusa CF-PC-Blend for everything. It offers excellent printability while still making strong parts. It's downfall is that it doesn't bridge too well since you shouldn't use a fan due to layer adhesion problems. 
Another excellent option is CF-PETG. This is about 1/2 the price of the Prusa CF-PC-Blend and it is very close in performance in this application. CF-PETG also offers some color choice as well if that is important to you. 
My recommendation would be to use one of those two filaments if you just want it to work. If you want to try an optimize feel free to experiment but keep your build adhesive free so that parts can be changed out if something doesn't work as expected.

* Be sure to use a wide, abrasive resistant nozzle when printing CF-Filled filament. I use the 0.6mm Diamondback Diamond tip nozzles with excellent results.
 
### Orientations and print settings for parts here:

Pillow Blocks - Lay flat and turn such that the built-in bridge ring support is on the print bed. Keeping that outer diameter as clean as possible is critical. Add a little too much elephant foot compensation. Nail you extruder calibration, else these will drive you mad when you press the bearing in and crack the block in half.

The center parts called "Gimbal Core" have built in bridge supports on the unsupported center holes. You should only need support around the bearing bosses but be generous with support there as you want those bosses to be very accurately printed. The bearing bosses have holes in the center for a threaded insert. This allows clamping of the bearings in place to overcome any sag or warping of the printed parts over time. I used variable layer heights so that the bearing bosses had very fine layers but the rest of the height transitioned to coarse layers for added strength / speed in printing.

Pulleys - All my Pulleys should be printed with the boss pointing up and the countersink for the bolts facing down. They CAD is designed with built in support in the form of bridging supports, so you shouldn't need to use support for any pulley in this design.

Main Arms. I printed these as you'd expect but added extra perimeters (4 or 5) since all the force of the gears goes through the arms. I used 0.16mm layer height to get good round bearing surfaces. 50%+ infill.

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
Mabo1972's / Propeller's version of this says it has a 70t belt. It does not. It's actually a 60T belt.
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
The reduced distance and more compact dimensions of the roll axis mean that a smaller gear ratio maxes out the capability of the roll axis. I used a 96T gear that still allows engagement on the motor pulley but gives a 6:1 gear ratio, up from 5 in Propeller's / Mabo1972's design. Both axis' use the belt clamp method for securing the open ended belt.

Testing is ongoing to see if the more commong HTD-3mm pitch belts will also work well. Will update this repo if it does. 

 