Moving from Kerbin to Earth
===========================

Growing up on Kerbin, we often learn facts about the universe that just don't apply when we move to Earth.

1. **Myth:** Rocket engines all throttle down to 0.1%.

    **Fact:** In fact, very few rocket engines throttle; engines designed for landing (like the LMDE) do--that's called deep throttling, and the LMDE got down to about 10% max thrust--and some modern first-stage engines do, to decrease G loads on the crew (called shallow throttling, i.e. down to 70% or so).  The RS-25 Space Shuttle Main Engine (SSME) is an example of the latter.

2. **Myth:** A "gravity turn" means flying up to 10km and pitching over 45 degrees.

    **Fact:** In fact, a gravity turn is exactly what its name implies: a turn caused by gravity. To perform one, kick over to about 85 degrees pitch when you reach 100m/s (or slower, if you have higher than 1.5 liftoff TWR). Then *don't touch the controls* and, as the name implies, *let gravity turn you*. This is because every instant of time your engine is adding horizontal and vertical velocity, but gravity is only subtracting vertical velocity; this will tend to pull your velocity vector "down" over time, and the air will keep your rocket aligned with the velocity vector.

3. **Myth:** All fuels are created equal.

    **Fact:** In fact, rocket fuels are the subjects of books and hundreds of thousands of hours of research.  Each type of fuel is carefully selected for it's strengths and compatibility with the mission profile.  Kerosene-liquid oxygen (Kerolox), liquid hydrogen-liquid oxygen (Hydrolox), and storables are the three most common fuel types for chemical rocket engines, and each have their advantages and disadvantages.  Nuclear-Thermal Rockets (NTR) in most reference designs use liquid hydrogen as propellant, though are capable of using other fuels such as ammonia, methane, and water.  _Ignition!_ by John D. Clark is an entertaining informal history of the subject of rocket fuels. Just to put it in perspective, a modern kerolox mixture is about 1kg/liter and yields around 350s specific impulse in vacuum, whereas LH2 (as used by a NTR) is 1/14th as dense (0.07085kg/l) and may yield up to 1000s in a NTR. Hydrolox is only 1/2.84 as dense as kerolox, and provides up to around 460s specific impulse in vacuum. The advantage of hypergolic storables is that they do not 'boil off' since they are liquids at room temperature (storable) and ignite on contact with each other (hypergolic), as well as often being more dense (up to well over 2kg/l) but have much, much lower performance.

4. **Myth:** Rocket engines are infinitely restartable.

    **Fact:** In fact, restarting an engine is a tricky prospect and requires just the right conditions, and most engines only have a limited number of restarts.  [Issues such as freefall causing propellants to float away from their feed lines complicate the matter.](http://en.wikipedia.org/wiki/Ullage#Rocketry) To solve this, LVs use small motors called "ullage motors" to settle the propellants before igniting their main engines. Spacecraft often use RCS for this purpose.

5. **Myth:** Gyroscopes are magical all-powerful devices, you can turn a spacecraft on a dime with them.

    **Fact:** In fact, attitude on spacecraft is often handled through the use of gimbaled thrust and reaction control thrusters.  Gyroscopes have limited ability to modify the attitude of a spacecraft, especially under thrust, and can only change apply torque for so long since doing so spins them up. Eventually they have to be "spun down" with RCS. They are used for very fine, low-torque applications, like keeping ISS oriented correctly with respect to Earth or keeping a telescope oriented just so.