#RealPlume
RealPlume is a mod that's contained within Realism Overhaul, adding realistic plume effects to all the engines supported by Realism Overhaul using the SmokeScreen Mod by Sarbian.  The easiest way to add a plume to an engine is using the pre-fabricated plumes in the `GameData/RealismOverhaul/SmokeScreen_EffectCfgs/_Generic_Plumes/` directory.  The first section that follows describes how to add a generic plume to an engine.  The next section shows examples of what each parameter does to the plume, and how to edit a plume config appropriately.

##Generic Configs
There are two benefits to using the generic configs.  First, it's a lot less work to add a plume to an engine, only having to specify a few parameters to adjust the plume to fit the engine.  Second, if we discover an inaccuracy in one of the plumes, the fix can be applied to every plume in the set by changing one config, rather than combing every engine config for the fix.

###Step 1 - Select your engine:
If you don't know what the engine is titled in its part file, add a `.cfg` file in your GameData directory with the following text in it:  

    @PART[*]:FINAL
    {
        title = #$name$
    }

This will replace the in-game title of the engine with the title used in the part file.  Conveniently, it also sorts the parts in-game in alphabetical order.

###Step 2 - Select a Prefabbed Plume
In general, you should select a plume based on the fuel your engine uses, and the atmospheric condition in which the engine is to be used.  For our example, we're going to configure the LR-79 (Which uses the stock MainSail part as a basis).  It's a first-stage engine, and the particular config we'll be working with uses Kerosene and Liquid Oxygen, so we'll be using the **Kerolox-Lower** prefab config.  Screenshots of the available plumes are shown at the end of the document to help in choosing a good prefab configuration.

###Step 3 - Add the Plume to the Part
This part is pretty easy.  Add a config to the `GameData/RealismOverhaul/SmokeScreen_EffectCfgs/` directory (preferrably in a sub-directory named after the mod you're working with).  Here's what we're adding for the LR-79 - contained in `liquidengine1-2.cfg`:

    @PART[liquidEngine1-2]:FOR[RealPlume]:NEEDS[SmokeScreen] //H-1/RS-27
    {
        PLUME
        {
            name = Kerolox-Lower            //pre-fabbed plume you want
            transformName = thrustTransform //which transform to attach the plume
            localRotation = 0,0,0           //Any rotation needed
            localPosition = 0,0,0           //Any offset needed
            fixedScale = 1                  //Size adjustment to resize to engine
            energy = 1                      //Adjust length of plume
            speed = 1                       //Adjust speed to fit resize, 
                                            //generally close to 1:1 with scale.
        }
        @MODULE[ModuleEngines*]
        {
            @name = ModuleEnginesRF
        }
        @MODULE[ModuleEngineConfigs]
        {
            %type = ModuleEnginesRF
            @CONFIG,*   //Add the effect to every engine config
            {
                %powerEffectName = Kerolox-Lower
            }
        }
    }

Alternately, you can add multiple `PLUME` blocks if the different `ModuleEngineConfigs` CONFIGs use different fuels, or are designed for different stages / atmospheric conditions.  To do this, call out the different plumes like so:  

        @MODULE[ModuleEngineConfigs]
        {
            %type = ModuleEnginesRF
            @CONFIG[F-1A]
            {
                %powerEffectName = Kerolox-Lower
            }
            @CONFIG[RS-25D]
            {
                %powerEffectName = Hydrolox-Lower
            }
        }

Finally, double check in the original part file for the transformName.  Nearly always called out as `thrustVectorTransformName = thrustTransform`, but there are exceptions often enough to warrant the double-check.  The `thrustVectorTransformName` always resides in the `ModuleEngines`, `ModuleEnginesFX`, or `ModuleEnginesRF` node, and it references the title given to the thrust vector in the part's game model.

A nice easy way to find out exactly what it's called is to open ModuleManager's `ModuleManager.ConfigCache` in a text editor and search for your part's name in that file.

###Step 4 - Tweak the plume to match the Part
Once you have your part set up with a config, it's time to go in-game and see our handiwork (and size the plume to match the part).  Your setup in-game should look something like this:
