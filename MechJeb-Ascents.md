Please first see the [False KSP Lessons](https://github.com/KSP-RO/RealismOverhaul/wiki/False-KSP-Lessons) page regarding what Gravity Turns actually are. MechJeb can be used to fly an actual gravity turn: launch, pitch over to 85 degrees at 100m/s, and use MJ's attitude controls to stay fixed to Surface Prograde.

This guide will teach you how to use MechJeb to fly a pitch program that works decently well for RSS.

* First, edit your "Ascent Path Shape". set your "turn start" to Velocity: 100 m/s or as close as you can get the slider to that. Altitude is irrelevant, but set it at 2000 m just to be on the safe side.

* Second, you want to set your "turn end" altitude and your "turn shape" such that deviation from your velocity vectory (the surface prograde indicator) is minimized. For your average two-stage rocket with a decent second-stage TWR (i.e. starts around 1, ends at maybe 3 or 4), a turn shape of 40% and apoapsis of at least 175km will do just fine. The "Limit AoA" control in the ascent guidance window will keep your deviation from surface prograde to within that many degrees while in the atmosphere, but it tends to severely limit your altitude turn while in atmosphere. This limits its use to low-gimbal stages during periods of high Q.

* Third, you fly a test ascent with "show ascent path" turned on. Watch how close the purple target (and your rocket's nose) is to the velocity vector. Adjust your turn shape and turn end to taste so you get the pitch program you want with the desired apogee and lowest steering losses. Alternatively, this can help to show when MechJeb isn't getting near where it wants to be- for some reason, it doesn't handle multiple gimballed engines in combination with FAR all that well. 

* You'll also need to tweak the final angle quite a bit during flight to keep it pointing above the horizon. A deviation of ten to twenty degrees is not uncommon, and at the later stages of flight, won't affect the circularization TWR all that much. 

* Once your projected apogee hits the desired apogee, shut down the autopilot, turn on RCS, and set Smart ASS to prograde. Then, go to Maneuver Planner->Circularize->At Next Apoapsis, hit "create Node", then make Smart ASS to NODE. You'll have to guess at the time it takes to circularize- with a decent TWR stage, it's best to begin circularization at a minute 15 seconds or so until the node. (MechJeb is awfully finicky about which way it's pointing, leading it to waste almost all of the RCS on the way up to the node.)
