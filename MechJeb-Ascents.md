Please first see the [False KSP Lessons](https://github.com/KSP-RO/RealismOverhaul/wiki/False-KSP-Lessons) page regarding what Gravity Turns actually are. MechJeb can be used to fly an actual gravity turn: launch, pitch over to 85 degrees at 100m/s, and use MJ's attitude controls to stay fixed to Surface Prograde.

This guide will teach you how to use MechJeb to fly a pitch program that works decently well for RSS.

*First, set your "turn start" to "the altitude at which you reach ~100m/s." This will be something like 1km if you have a 1.5TWR at liftoff, 1.5km if 1.2TWR, or something like 0.5km if 1.7. If you have a 2+ TWR at liftoff (from solids, say) you probably want to start your turn at 0.01km.

*Second, you want to set your "turn end" altitude and your "turn shape" such that deviation from your velocity vectory (the surface prograde indicator) is minimized. For your average two-stage rocket with a decent second-stage TWR (i.e. starts around 1, ends at maybe 3 or 4--that is, like Titan II rather than modern LVs) you might want to set turn at at 150km and turn shape at 50.

*Third, you fly a test ascent with "show ascent path" turned on. Watch how close the purple target (and your rocket's nose) is to the velocity vector. If it gets out of line by more than 5 degrees when below 80km, adjust turn end and turn shape.

*Fourth, if you find yourself circularizing after apogee (very common with low-thrust second stages), once you reach apogee you need to play with "end angle" to keep your vertical speed zeroed. Don't touch it until after apogee, mind. Then raise it until your stage is pointing vertically enough to offset gravity; as you speed up you gradually lower that angle until it reaches 0 (no up-thrust needed) at circularization.