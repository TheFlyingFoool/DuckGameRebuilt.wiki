🚫 **DO NOT USE THE STEAM WORKSHOP MOD ON LINUX!**  
You dont need the mod to join DGR-only lobbies. Follow the steps below to install DGR. (DGR isnt a normal mod it's a full client replacement. the workshop mod is simply an installer)

## Installation
1. Install the `mono-complete` package (if you experience issues with the system package please follow the [monoproject guide](https://www.mono-project.com/download/stable/#download-lin))
2. Download the [latest version of DGR](https://github.com/TheFlyingFoool/DuckGameRebuilt/releases/latest) and extract the ZIP file to any user-owned location. (such as Documents)

## Playing
* Make sure Steam is running
* Go to the folder where you extracted DGR
* The game launcher is DuckGame.sh. You can run it in 3 ways:
  * run `./DuckGame.sh` from a terminal in the folder
  * double click it from file explorer 
  * add it as a non-steam game.  

If nothing happens you may need to mark it as executable like this. If you get `bash: ./DuckGame.sh: Permission denied` or nothing happens, run `chmod +x DuckGame.sh` to mark it as executable and then try again. (to easily open a terminal from the file explorer you can right click in the folder and do "Open in Terminal")

## Where is my save data? (custom levels/hats too)
On native linux your save data is stored in `~/.config/DuckGame` as opposed to the AppData or Documents folders on windows.  
If you are missing your arcade progress and room data you may need to copy it from your proton duck game (if you loaded your progress there) which should be stored in `~/.steam/steam/steamapps/compatdata/312530/pfx/drive_c/users/steamuser/AppData/Roaming/DuckGame`

## (Optional, Advanced) Fixing the Steam Overlay and Steam Launch feature
Steam still thinks that Duck Game is a windows-only game that needs to be run through proton on linux. To get it to launch Duck Game natively will take a bit of a workaround.
- Go to your steam Duck Game folder and delete the contents. Copy the contents of DGR in place of it.
- Download [this file](https://github.com/TheFlyingFoool/DuckGameRebuilt/blob/master/libFNA-alt-libs/UseMonoNotProton) (click the "download file" button in the upper right), copy it to your Duck Game directory, and make it executable with `chmod +x UseMonoNotProton`
- Now set your steam launch arguments for Duck Game to the path to UseMonoNotProton (in quotes) with %command% at the end like so (with your path instead though)

![image](https://github.com/user-attachments/assets/ffacf36f-682c-4ebd-b5a2-4382e0873f2d)

Thanks to @malsententia for figuring this out!