The [Duck Game modding guide by Michael Palmos](https://toqoz.fyi/duck-game-mods.html) is a good place to start for newcomers, and is still largely relevant today. 

## Rebuilt-Specific modding information
- You can reference the DGR exe instead of the DG exe and have access to DGR-specific things, but then your mod will only be compatible with DGR, and so you'll need to mark the DGR workshop mod as a dependency. 
- You can also add a `NoRecompilation` tag to your `mod.conf` to prevent DGR from recompiling your mod to be compatible with DGR. This is similar to the `NoCompilation` flag from the base game which prevents DG from using it's inbuilt compiler to compile your mod.