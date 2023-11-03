# DuckShell
DuckShell is an alternative command engine for the DevConsole. It offers many advanced features, such as running multiple commands consecutively in one command, using a command's output inside another command, native variable support, basic arithmetic and string manipulation/comparison, and built-in command autocompletion.

DuckShell is also mostly compatible with the vanilla command engine, so most automated things that execute console commands still work, with the only exceptions being the newly added syntax and rare exceptional command name changes.

DuckShell supports external scripting as well, in the form of .dsh files. These files can be put in your ~/config/DuckGame/Scripts/ directory, located in %APPDATA% on windows, or ~/.config/ on linux. These files can then be executed on demand with the `source <file name>` command, and can even be run on startup if you use the `-command 'source <file name>'` launch argument.

# Syntax
## Overview
In DuckShell (DSH), most things are a command themselves. Want to add two numbers? use the `+` command, and thus comes the syntax `+ 2 2` to add 2 and 2, where `+` is just the name of the command. The same is for getting and setting variables, with `get` and `set`, and various others features.

You can also make any special character be treated as a normal character by using a backslash (`\`) before it, and even backslashes themselves. This can be useful for if you want to use said special characters even when using them as usual would cause unwanted behaviour.

I'm not gonna explain all the commands here, since you can see every command and it's description with the `help` command in-game.
## Big Strings
Using the syntax `[big string]` will make it so everything inside the square brackets is treated as a single word.

This can be used when a command accepts multiple arguments, but you want something with whitespace as one argument, such as in the `join` command, where you may want pure whitespace or text containing whitespace being treated as a single argument.

Big strings are active by default when writing the last argument of a command, such as in the `echo` command, which has only one argument. So `echo 1 2 3` can also be seen as `echo [1 2 3]`, however, `join 1 2 3` is not the same as `join [1 2] 3`, because it expects multiple arguments, and non-last arguments will be taken separately.
## Inline Commands
Using the syntax `{inline command}` inside of your command will run what's inside the curly braces and use it's output value in place of the inline command.

For example, the `ping` command returns "Pong!", which you can use with the `join` command to have something like `join [The robot says: ] {ping}`, which prints "The robot says: Pong!".

This is most prominent with getting the value of variables or doing dynamic arithmetic, since those are handled as commands, and need to be executed separately inside of the command before being handled.
## End Command
Using semicolons (`;`) will end the current command, and begin executing whatever follows the semicolon as another command.

The semicolons also have to be separated by whitespace from any other text, or it will be treated as part of that text (i.e, it can't be touching anything but air).

This is mostly useful for writing scripts, where you need more complexity in executing multiple commands, as well as readable formatting for your script.

Also importantly, if one command fails in the chain, everything else will end and fail with the same error.
## Comments
Surrounding text with hashes `#` will make it a comment, and will be ignored by the DSH interpreter.

This is only really useful for scripts.