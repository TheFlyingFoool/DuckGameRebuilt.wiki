# Major Changes
* Ported Duck Game from XNA to FNA.
* Native Linux compatibility. No need for proton or other compatibility layers
* Mod support has been added, letting the majority of mods work natively on Linux.
* Massive Optimizations!
  * Collision optimizations with spatial hash mapping.
  * Rendering optimizations via a sprite atlas and graphics culling. Graphics things will reuse render objects more aggressively compared to vanilla Duck Game.
  * Blocks and other things have been made to not update when they don't need to (via `Level.AddUpdateOnce`) without sacrificing functionality.
  * Bouncy `PhysicsObject`, items in item spawners, and items resting on holdable platforms (ex: Crates and barrels) no longer do unnecessary physics updates.
  * A number of collision checks have been switched in classes to not check the entire level (`Door.cs`, `PurpleBlock.cs`, etc) as well as some doing checks when it's not needed.

# Features
### Client-Side
* Added a tab for rebuilt specific options in the options menu.
* Added binds in title screen that allow the user to instantly go to the editor or lobby.
* The arcade remembers the last hat you wore.
* You can favorite hats in the hat selector for easy access.
* You can use up to 8 Controllers locally compared to vanilla Duck Game's 4.
* Significantly more controllers are natively supported, third party software is not needed to use nearly any controller.
* Added Level favoriting in the Editor. The favorited level will automatically load when you launch the editor.

### Toggleable/Adjustable features
* Added setting that allows to choose in what level the game should start up in (Title screen/Editor/Arcade/Lobby)
* Added Discord Rich Presence, which displays whether you're in the arcade, level editor, or in a match.
* Added Camera unfollow, which makes distant ducks not affect the camera when it's too zoomed out.
* Added "Dubber Speed", which makes menu options selectable using keyboard numbers 1-9.
* Added random weather, a purely cosmetic change that will give occasionally give some maps rain or snow. The amount of particles when snowing/raining can be adjusted in Rebuilt options.
* Added Pre-load levels which allows custom levels to be loaded on game startup preventing freezing when selecting them online
* Added Name tags which show the player names at the start of every round to locate each other easily
* Added GUI Name Display configurable to show current score or which players are dead
* Added Online Physics setting to allow for physics to be consistent with multiplayer when playtesting levels
* The mouse can now be used in menus.
* Sprite atlas and Graphics culling can be toggled for debugging purposes.
* Global particle multiplier can be adjusted.
* Rebuilt users can tell each other apart through heart icon indicators.


# Bug Fixes
* Fixed LAN bug where the game could not find another LAN lobby if steam isn't open.
* Fixed LAN bug where the game would not be able to show up for other players due to certain network configurations.
* Fixed the chat and DevConsole automatically closing by themselves upon being opened.
* That one paint puddle on the title screen now renders properly.
* The arcade challenge GUI (timer) no longer disappears when pausing and unpausing.
* The player will now automatically respawn in the arcade, title screen, and rock throw if they are killed to prevent a softlock.
* Fixed exploit where windows could be made to spawn too many particles.
* Fixed exploit to prevent DuctTape taping itself.
* Fixed TV SFX not syncing online
* Fixed deleting a profile while having it selected crashing
* Fixed Purple Block items spawning on the wrong place
* Fixed uncountable exploits to crash other clients with

# Modding
* Added `.isUsingRebuilt` to Profile.cs
* Added `[AutoConfigField]` saving whatever variable its applied to on exit to a file and setting it on startup
* Added `Level.current.AddUpdateOnce` for adding a thing and it only being updated once
* Added `.initemspawner` to `PhysicsObject.cs`
* Added `.shouldbegraphicculled` to Thing.cs true by default, set to false if the thing is being culled too early or graphical glitches occur with it
* Added `.shouldbeinupdateloop` to Thing.cs true by default, set to false if the thing is only doing draw calls or doesn't need to be updated
* Added a deconstructor for `Color.cs` and `Vec2`
* Added `spsupport` to Material which should only be true if the shader can also work with the sprite atlas 
* Implemented `NoPreloadAssets` parameter in mod.conf to prevent the game from loading unnecesary assets located in the content folder
* Implemented `NoRecompilation` parameter in mod.conf to prevent DGR from recompiling the mod to FNA, if you're using this you'll have to compile the mod directly to FNA and it will make it DGR exclusive. You'll most likely want to use this for quickly debugging without the need of recompilation
### Dev Console
* Implemented better number and vec2 parsing allowing for math to be executed
* Added clear command to clear the devconsole
* Added `rep <TIMES> <COMMAND>` allowing a command to be repeated multiple times
* Added `testdg` which starts up another dg instance and joins the local lan lobby instantly