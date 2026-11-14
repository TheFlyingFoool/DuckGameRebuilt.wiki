🚫 **DO NOT USE THE STEAM WORKSHOP MOD ON LINUX!** 🚫  
You dont need the mod to join DGR-only lobbies. Follow the steps below to install DGR. (DGR isnt a normal mod it's a full client replacement. the workshop mod is simply an installer)

# Linux Installation Methods
| Installation Method  | Recommended for |
| ------------- | ------------- |
| [Using OS Mono](#installation-os-mono) | Modders and developers |
| [Appimage](#appimage-installation) | Steam Deck or other distributions without SLD3 |
| [NixOS](#nixos) | NixOS users |

Be sure to read the [Linux FAQ](#linux-faq) after installing

## Installation (OS Mono)
1. Install the `mono-complete` package (if you experience issues with the system package please follow the [monoproject guide](https://www.mono-project.com/download/stable/#download-link))
2. Download the [latest version of DGR](https://github.com/TheFlyingFoool/DuckGameRebuilt/releases/latest) and extract the ZIP file to any user-owned location. (such as Documents)

### Playing
* Make sure Steam is running
* Go to the folder where you extracted DGR
* The game launcher is DuckGame.sh. You can run it in 3 ways:
  * run `./DuckGame.sh` from a terminal in the folder
  * double click it from file explorer 
  * add it as a non-steam game.  

If nothing happens you may need to mark it as executable like this. If you get `bash: ./DuckGame.sh: Permission denied` or nothing happens, run `chmod +x DuckGame.sh` to mark it as executable and then try again. (to easily open a terminal from the file explorer you can right click in the folder and do "Open in Terminal")

>[!WARNING]
>**You must launch the game this way every time unless you follow [Fixing Steam Launch and Steam Overlay](#(optional)-fixing-steam-launch-and-steam-overlay)**

## AppImage Installation
1. Download the [latest AppImage](https://github.com/TheFlyingFoool/DuckGameRebuilt/releases/latest/download/DuckGameRebuilt.AppImage)
>[!TIP]
>Use an AppImage manager such as [Gear Lever](https://github.com/mijorus/gearlever) for automatic updates
2. Run and play!
>[!NOTE]
>Add the AppImage as a non-steam game to use the Steam Overlay

## NixOS
Refer to [this repo](https://github.com/klof44/DuckGameRebuilt-Nix)
  
# Linux FAQ
  
## Where is my save data? (custom levels/hats too)
On native linux your save data is stored in `~/.config/DuckGame` as opposed to the AppData or Documents folders on windows.  
If you are missing your arcade progress and room data you may need to copy it from your proton duck game. If you loaded your progress from within proton already, **copy it from** `~/.steam/steam/steamapps/compatdata/312530/pfx/drive_c/users/steamuser/AppData/Roaming/DuckGame` **to** `~/.config/DuckGame` (may need to adjust if you're steam is installed elsewhere)

## (Optional) Fixing Steam Launch and Steam Overlay
Steam still thinks that Duck Game is a windows-only game that needs to be run through proton on linux. To get it to launch Duck Game natively will take a bit of a workaround.
- Make sure you have already installed Duck Game from Steam, this will not work otherwise.
- Go to your steam Duck Game folder and delete the contents. Copy the contents of DGR in place of it.
- Set your steam launch arguments for Duck Game to `"$HOME/.steam/steam/steamapps/common/Duck Game/DuckGame.sh" # %command%` (or wherever your Duck Game install is)
<img width="606" height="124" alt="image" src="https://github.com/user-attachments/assets/6c3dcc26-ca6e-4d02-8119-aa7eaf00dcee" />


Thanks to @malsententia for initially figuring this out and to [Lgmrszd](https://github.com/Lgmrszd) for vastly simplifying it!