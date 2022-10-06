# Major Changes
* Ported Duck Game from XNA to FNA
* Native Linux compatibility, alongside mod support for most mods
* Optimized Duck Game by a TON (thank dan)
  * Collision optimizations with spatial hash mapping
  * Rendering optimizations via a sprite atlas and graphics culling and making some times of graphics things reuse render objects when possible more aggressively
  * Blocks and other things don't update when they shouldn't (via Level.AddUpdateOnce) and the functionality for still like rockets has been adapted to support this
  * Bouncy PhysicsObject and items in ItemSpawners stop unnecessarily updating physics and items resting on top of holdable type platforms ie boxes, barrels, etc
  * A number of collision checks have been switched in classes to not check the entire level (Door.cs PurpleBlock.cs etc) as well as some not doing checks when its not needed

# Features
### Client-Side
* Added a tab for rebuilt specific options
* Added quick switching in title screen allowing to go instantly to the editor or lobby
* Amount of particles can be changed in rebuilt options (from x0 particles to x8 particles)
* The arcade remembers the last hat you wore
* You can favorite hats in the hat selector for faster access
* More than 8 controllers are supported (Can be changed to 0 for performance if you only use kb)

### DG Rebuilt Only
* Rebuilt users can tell each other apart (Effect be changed in rebuilt options)

# Bug Fixes
* Lan Bug Where it would be unable to find another lan lobby if steam isn't open
* Lan Bug where it would not be able to show up to other people for some weird type of network configurations
* The Chat in game no longer has that one bug where it just automatically closes it self same with devconsole
* That one paint puddle on the title screen now renders properly
* The arcade challenge GUI doesn't go away when pausing and unpausing
* Softlocking in the title screen and rock throw and arcade is no longer possible
* Fixed window softlocking when spawning too many particles
* Fixed DuctTape softlocking when duct taping itself

# Modding
* Added .isUsingRebuilt to Profile.cs
* Added [AutoConfigField] saving whatever variable its applied to on exit to a file and setting it on startup
* Added Level.current.AddUpdateOnce for adding a thing and it only being updated once
* Added item spawner to PhysicsObject.cs
* Added .shouldbeinupdateloop to Thing.cs true by default, set to false if the thing is only doing draw calls or doesn't need to be updated
* Added a deconstructor for Color.cs and Vec2
* Added spsupport to Material which should only be true if the shader can also work with the sprite atlas 
### Dev Console
* Implemented better number and vec2 parsing allowing for math to be executed
* Added clear command to clear the devconsole
* Added rep <TIMES> <COMMAND> allowing a command to be repeated multiple times
* Added testdg which starts up another dg instance and joins the local lan lobby instantly