[SIZE=4][B]Contributing![/B][/SIZE]
Realism Overhaul is made possible by the community, so many mods and config files are provided by people who care deeply about Kerbal Space Program and its players.  Please be considerate when requesting help, or demanding changes.

If you do need help putting together a config file for Realism Overhaul, join us on the Realism Overhaul IRC channel, found at irc.esper.net - channel #RO ([URL="http://webchat.esper.net/?channels=RO"]link to web IRC client[/URL])
[spoiler=Guide to Contributing]
Contributing to Realism Overhaul is quite simple, and anyone can do it!
Steps:
[LIST=1]
[*]Find an issue, or select an unsupported mod in the REWORK folder (or from the WIP list)
[*]Install that mod with Realism Overhaul (You might want to slim down your GameData folder on your testing installation of KSP, delete any mods that you're not directly testing).
[*]Install [URL="http://forum.kerbalspaceprogram.com/threads/35018"]PartCatalog[/URL] so you can filter out everything except the parts you want to mess with. (You may have to click 'auto-tag' the first time you launch the game with this installed.  It may take a while.)
[*]Check over all the parts in the part pack.
[*]If anything doesn't work, look at the Realism Overhaul .cfg file (located in the Realism Overhaul GameData directory) and see if you can figure out why.  If you can't, ask here, someone will be able to help you!  (For the basics of Module Manager Config Files, check out [URL="http://forum.kerbalspaceprogram.com/threads/55219-0-25-Module-Manager-2-5-1-(Oct-08)-Win64-must-die-edition"]this page[/URL] or ask questions.  Always ask questions.
[*]If you're really puzzled, often-times the output_log.txt can help.  Have a look! Search for the part you think might be causing the problem, or just look at the end of the file and see why the game crashed.
[*]Check the real life equivalents of the parts, make sure the stats match.
[*]Once you have a nice polished mod, make a Fork of the Realism Overhaul Github Repo, update your file in there, and post a Pull Request (all outlined [URL="https://help.github.com/articles/using-pull-requests/"]here[/URL], or just ask for help)
[*]I'll review and accept your changes, and post them to the Realism Overhaul mod once everything looks good, and you get to be added to the list of awesome people who helped make Realism Overhaul awesome!
[/LIST]
[B][COLOR="#0000FF"]Remember: No one starts out good at programming, or making KSP config files.  
"Sucking at something is the first step to being sorta good at something!" 
[INDENT]-Jake the dog.  [/INDENT]
So get out there and give it a shot![/COLOR][/B]
[/spoiler]

[SIZE=3][I]FAQ:[/I][/SIZE]
[spoiler=FAQ]
 
[B]Q: What is Realism Overhaul (RO)?[/B]
A: Realism Overhaul is a set of ModuleManager patches which transforms KSP parts (both stock and mods) into 1:1 replicas or representative of real world performance. While totally separate, (although created by the same person - CHEERS to NathanKell), RO and RealSolarSystem (RSS) are complimentary. Neither 'requires' the other for KSP to run, but your experience is going to be severely and awkwardly changed without them together. Note that compared to a stock Kerbin universe your experience will be totally changed compared to that of what RSS and RO provides. These two combined effectively turn the 'game' of KSP, into a space simulator in which you can design and fly real missions using real numbers.
 
[B]Q: What should I know about Realism Overhaul?[/B]
A: There is a lot. Whatever you have 'learned' about space travel using a stock Kerbin universe, forget it. KSP was designed around 'playability', and making things 'easy'. RSS and RO when used together makes space travel as hard as it gets. Gone are the days of lifting off straight up until your wanted apoapsis is obtained, then waiting until that point, turning 90 and powering until orbital velocity is achieved...well, you can do that still, but it's time you learn more efficient flight paths or your vehicles are going to be considerably larger than required and necessary.
 
[INDENT][B][I]Changes:[/I][/B]
*New generic size system: 0.5m, 1m, 1.25m, 1.5m, 2m, 2.5m, 3m, 3.5m, 3.75m, 4m, 5m, 6m, 7m, 8m, 9m, 10m - This is achieved via TweakScale.
*Modified ElectricCharge system. 1EC/s = 1kW.
*Realistic battery and solar panel numbers, and usage for RT2 antennae. Solar panels don't produce much, but they're light.
*RTGs are now modeled after real counterparts.
*DRE Heat shields now support RSS, with new heat shields added based on new size system.
*Stock/Generic pack masses have been tweaked for realism.
*Realistic use of Reaction Wheels. Very few parts have them, and those that do have realistic forces. Most vessels will require some form of Reaction/Attitude Control System.
 
[B][I]Engine Support:[/I][/B]
Realism Overhaul now comes integrated with the RealEngines set of engine patches (originally by SFJackBauer). It gives engines the stats of real-world engines that look similar, like NovaPunch K2-X -> J-2. No action is required to use RealEngines. While there are other engine modifications available. RO and the integrated RealEngines provide the the most realistic set of engines available in KSP.
 
Realism Overhaul natively supports NathanKell's "Reaching for the Stars" engine pack, which gives engines "realistic'ish" stats with a real-world flavor without being clones. If you want some small Career Mode support and have installed Realistic Tech Progression Lite (RPL), then the RftS engine pack is REQUIRED. Once installed, RftS DISABLES RealEngines. The RftS Pack can be downloaded from the fourth post here: [url]http://forum.kerbalspaceprogram.com/threads/57833[/url]. Soon RPL will work with RealEngines, at that time the RftS engine pack should be removed to gain RealEngines capability back.
 
Realism Overhaul also natively supports "StockAlike" engine configurations. If "StockAlike" is installed then ALL RealEngines will be DISABLED. I personally do not recommend this option as it goes against everything Realism Overhaul stands for, however, the option is there.
 
[B][I]NOT Supported at this time:[/I][/B]
 
[I]Career mode.[/I] That means, no tech tree, no good cost system, contracts, the whole nine yards. It's enough work just getting things to work at all, let alone to take the time to ensure there is a good natural progression for career mode. So at this time, the only thing supported is 'sandbox' mode. If somebody else wants to take that part of the project on, please let me know. Otherwise it is the last on my list, and anything new that comes up will be placed in front of it as well. It is that low on my priorities list.
 
[I]Effects:[/I] As comprehensive as this mod is, I have not, and am not working on effects. This includes engines and any other part. This means that effects for some engines aren't going to match what they actually look like. If somebody wants to start working on them, please PM me, get a git account, and issue pull requests as you work on them.
 
[I]Original Mod Craft Files:[/I] Craft files (*.craft) that come with the original mod and other built by fans designed around the original mod WILL NOT WORK. This is a KSP limitation. Not a problem with RO/RSS or any of it's dependencies. The manner in which craft files are saved prevents their use when parts are changed in any way from which the craft files were originally built from. In the future, RO will include new craft files made specifically for/with RO. At this time there is also a RO/RSS craft repository thread. Beware, craft files with parts that have been scaled with TweakScale will also fail to load properly.
[/INDENT]
 
[B]Q: What do I need to run Realism Overhaul?[/B]
A: Realism Overhaul uses a set of 3rd party mods to enable certain aspects of realistic flight/performance/etc. Without these, 'realism' will not exist. Memory footprint (except RSS) is quite small so having them (you likely might already) is not going to produce a performance hit. Therefore, each one of these mods listed as REQUIRED are just that: see next question.
 
[B]Q: I don't want to install ****** (some required mod), what will happen, what should I do?[/B]
A: The mods marked as required are just that -- required. Without it, things may break unexpectedly, your game will not play in the manner intended, and your life will be more difficult than it should be. For example, if you don't install FAR, you will need about twice the rocket you would need in real life. Realism Overhaul+RealSolarSystem is designed around these dependencies. [I]We can't offer support if you haven't installed RO and the required mods as directed.[/I]
 
[B]Q: I want to install ********, but it's not on the supported list, what happens?[/B]
A: Don't know. If it's not on the list, then it hasn't been tested and therefore there is no guarantee if it will work or not, and there will be [I]NO SUPPORT[/I] for any issues that it may cause. If that mod is just parts, be warned now, it's behavior will likely cause you nothing but pain and anguish simply because it's performance is not what it should be, UNLESS it was designed for the real world. Likely it was not and things were 'kerbalized' so as not to be over powered. If you really like that mod, and you want it supported, then put in a request.
 
[B]Q: My engines don't throttle! How can I fix this?[/B]
A: You don't, and we won't. It's working as designed. In real life, a majority of rocket engines don't throttle at all. A few throttle down to about 60-70% (like the SSME) to lower crew G forces on launch and to limit stress on the stack (especially at Max Q). Only a tiny, tiny few actually "deeply" throttle--basically just engines designed for landers. As more and more engines are added, your options will increase, but again, there aren't many engines that do throttle. Such is life. Welcome to Realism Overhaul.
 
[B]Q: What happened to nodes to hide the tank bloat on engines? Are you going to add them back?[/B]
A: They were removed, and no I'm not planning on it.
 
[B]Q: This mod is unbalanced. Sizes, thrust, mass, Isp, etc just don't make sense. Part A is 2x bigger, 1/10 the thrust and 33% better Isp than part B. This has to be wrong, when will it be fixed?[/B]
A: Well...it's not wrong. Seriously. It's not. Remember how we told you you needed unlearn or forget everything you have learned. This is just one of many examples. KSP teaches you bad things about rocket engines. What matters for a rocket engine's thrust is its *throat* diameter, not its nozzle exit diameter. The expansion ratio (exit:throat) varies greatly between different rocket engines, dependent on the altitude at which they are designed to operate. A rocket nozzle is designed to expand the exhaust gas to ambient pressure. At sea level, that's 101.325 kPa. In vacuum...that's 0. Compare the XLR11 with the RL-10, for example. There are dozens/hundreds/thousands of documents out there describing the ins and outs of rocket design. Those are now what you need to know (if you want to learn). "Well, this is how it is/how I did it in [stock] KSP before." isn't the right answer, and almost every time is going to be flat out wrong. Trust us. What you see in Realism Overhaul is how it's supposed to be.
 
[B]Q: Seriously, this part doesn't have the right numbers compared to what I've read here, here, and here. What should I do?[/B]
A: The neat thing with this mod is that if you have a question about performance or something, do the research yourself with the real life component. IF what your research shows is grossly wrong with what you see in Realism Overhaul, then by all means, please point out the error. Typographical errors, or just plain missing something happens, best for everybody involved if you speak up, but PLEASE, do so AFTER you've done your research.
 
[B]Q: My parts are bigger/smaller than they were?[/B]
A: Yep, they sure are, and no, we are not going to change it back. Parts have been resized to approximate or duplicate real life. Such as this is Realism Overhaul, that is kind of the point. It's also because otherwise you may burn up or over-G on reentry; if you go about using real life masses (as Kerbal pods do) with 2/3rds the size, you'll end up with density 4x what it should be, and ballistic coefficient (ratio of surface area to mass) 1/2 what it should be. It's like the difference between reentry with a nuclear warhead, and reentry with a pod designed for crew survival.
 
[B]Q: Pods have been resized but the tanks don't match?[/B]
A: Most tanks found in 'generic' part packs have had TweakScale added, however their default size remains the same. We strongly recommend using Procedural Parts as your fuel tanks. They have unlimited size capability, allowing those odd sizes that dominate the space industry, including a lot of tanks especially U.S. based using the Imperial system. Generally, tanks found as part of more replica type mods have been sized to match their real life counterpart.
 
[B]Q: Some parts have CoM/CG offset from the true center of the part? AND/OR My craft won't fly straight, what is happening?[/B]
A: Some parts (even more will be soon) have had their CoM adjusted to approximate real life. Once again, no, we aren't going to change it back. Soon we will add a moving CoM to further enhance realism. Remember, this [B]Realism Overhaul[/B] not Kinda Sorta Maybe Real But Totally Fiction When Things Get Tough Overhaul. Besides, having an offset CoM is [I]very[/I] important for making controlled reentries. Your crew might not survive, and your pod might overheat, if you can't fly a lifting reentry.
 
[INDENT]CoM Related:
[B]Q: How do I make a controlled, lifting reentry with the Mk1-2 Pod?[/B]
A: See [URL="http://www.youtube.com/watch?v=gLnoKRuIdBM"]this awesome video[/URL] for a tutorial.[/INDENT]
 
[B]Q: My Realism Overhaul installation is broken/doesn't work/etc. What do I do?[/B]
A: First, go through these basic FAQ and see if your answer is there. If it is, great, problem solved. If not, follow the prescribed basic troubleshooting steps following the FAQ. If that doesn't fix it, THEN post your issue, [I]following the directions for your post[/I], otherwise be prepared to be chastised.
 
[B][U][I][SIZE=3]TROUBLESHOOTING:[/SIZE][/I][/U][/B]
So, none of the previous answers satisfied you or you still have problems.

1. RE-INSTALL. Start from scratch again.
 
[INDENT]a. Install a new fresh copy of KSP. A lot of times, starting over is THE best way to remove all doubt as to what is causing an issue, ensuring there isn't anything extra that may not be supported or wanted.
b. Ensure you have the latest version of Realism Overall and all dependencies
c. Install all dependencies, following individual included instructions except for any special instructions found here. (Notes on Mod List)
d. Install the latest copy of Realism Overhaul. There may be a good chance that a new version has been released, sometimes they are daily, just depends on how much was done. If that doesn't solve the issue, you may have a bug.[/INDENT]
 
2. RE-TEST. Does what was happening still happen??? Do this 2 or 3 times at least to verify.
 
3. GET YOUR LOGS. During your testing if the issue happens make sure you get the log. This is vital. No log, no support. Here's how to get the log we need:
 
[INDENT]Cause the problem. Quit KSP (if it hasn't crashed). Upload your output log (NOT ksp.log) to dropbox or something.
Windows: KSP_win\KSP_Data\output_log.txt OR KSP_win64\KSP_x64_DATA\output_log.txt (depending on which used)
Mac OSX: Open Console, on the left side of the window there is a menu that says 'files'. Scroll down the list and find the Unity drop down, under Unity there will be Player.log Aka Files>~/Library/Logs>Unity>Player.log
Linux: ~/.config/unity3d/Squad/Kerbal\ Space\ Program/Player.log[/INDENT]
 
4. POST. Now that you've got your 'evidence', now is the time to let us know what is going on.
 
[INDENT]a. State your issue.
b. State how you got your issue to occur. The more detail in these two steps the better it helps us to narrow down specific events.
c. Post a link to your log that you obtained in STEP 3.[/INDENT]
 
5. WAIT FOR RESPONSE. Somebody should answer your question pretty quick, but it may be a day or two.
 
6. READ, UNDERSTAND, FOLLOW DIRECTIONS PRECISELY. Sometimes we need more information, have a request for you to try, or advice. If we do, do what we say.
[/spoiler]