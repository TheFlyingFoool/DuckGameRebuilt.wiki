# Rebuilt commands

## Firebreak commands

This list is incomplete.

### Debug

`debug`

Command Description: "If this command still exists after release im gonna eat my shoes"

This command counts to 999 and prints out the counting process in the console. It does not print to new lines while incrementing, but the same line it started on.

### Bind

`bind <action> <hotkey> <command>`

Added by Firebreak, `bind` can bind a hotkey to a command, something that more sophisticated """hacked""" client mods often make use of.

Usage:

`<action>` can be `add`, `remove`, or `list`. `add` will treat the rest of the command as adding a new bind.

For example: `bind add j give player1 shotgun -i` will run the command `give player1 shotgun -i` when the key J is pressed.

`bind list` will show the index, which starts at 0.

`bind remove <index position>` will remove a bind from the index. Ex: `bind remove 0' will remove the first command in the index.

## Dan testing commands

A lot of these commands may be removed later. As the name implies, they are testing commands, and by no means permanent. I'm going to document them anyways because I am bored and someone might find this useful.

### Search

`search`

Displays a list of all open Duck Game lobbies in the console, as well as the steam ID for the host of each lobby.

### Steamjoin

`steamjoin <steam ID>`

Tries to join a game hosted by the provided steam ID.

### Lanjoin

`lanjoin <steam ID>`

Tries to join a LAN game hosted by the provided steam ID.

### Res

`res <width> <height> <ScreenMode>`

Changes the resolution and ScreenMode of the game.

The different values for ScreenMode are defined in the enum with the same name.
```
public enum ScreenMode
    {
        Windowed, 1
        Fullscreen, 2
        Borderless, 3
        Max, 4
    }
```
Ex: `res 1920 1080 1` would make the game windowed and change the resolution to 1920x1080.

### Windowtoggle

`windowtoggle`

Toggles windowed mode.

### Windowpos

`windowpos <x> <y>`

Changes the position of the Duck Game window on your screen.

### Tilescreen | DO NOT RUN THIS COMMAND

DO NOT RUN THIS COMMAND
DO NOT RUN THIS COMMAND
DO NOT RUN THIS COMMAND

`tilescreen`

Tilescreen will open as many Duck Game windows as possible to fill your monitor. It launches Duck Game windows with a resolution of 320x180, and spaces them exactly to where no Duck Game window overlaps with another. If you, for example, have a 1080p monitor with a resolution of 1920x1080, 36 Duck Games will launch to fill your screen. If you are like me and have an Ultrawide monitor with a resolution of 3840x1600, 106 Duck Games will open and bring your computer to its knees. This command was added just for fun by Dan, for Dan. Do not use it without understanding the suffering that launching dozens of Duck Game instances will place on your hardware.

### Rlevel

`rlevel`

Debugging command that prints out the number of random level "chunks" you have in your files, as well as their file paths. This command is useful if you are seeing different random maps from other players, as having too few or too many random level layouts can affect what you get for random pyramid levels.

### Random

`random`

Prints out a random value. Unfortunately, the value is always the exact same, as `random` uses the same seed of "42069" every time.

### testdg

`testdg`

A useful debugging command that launches another instance of Duck Game that will automatically try to connect to your LAN game. Your original instance needs to be hosting a LAN game for the new instance to join, though. Otherwise the new instance gets stuck trying to join a lobby that does not exist.

### Dr

`dr`

A debugging command that sets applicable controllers' light bars to Magenta.

### Savegraphic

`savegraphic`

A debugging command that prints out what sprites were not in the sprite atlas.

### Dantest

`dantest`

The code for this command is commented out, so the command does not do anything.

