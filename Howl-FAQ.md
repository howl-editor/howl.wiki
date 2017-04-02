# Configuration files

## Where is the init config file?

The init config file is located in `~/.howl/` and called either `init.moon` or `init.lua`, depending on which language you prefer.

## How can I permanently save my settings modified by the `set` command?

Option 1: Run the `save-config` command. This saves *all* current global settings into `~/.howl/system/config.lua`. This file is loaded on restarts and is overridden by any settings in your init file.

Option 2: Add code like the following to your init file:

```moon
howl.config.theme = 'Monokai'
```

# Key bindings

## How can I add a new key binding to an existing command?

Add code like the following to your init file:

```
howl.bindings.push({'editor' : {'ctrl_e': 'howl-moon-eval'}})
```

Here the `ctrl_e` specifies the keystroke of pressing `Ctrl` and `E` together and binds it to the `howl-moon-eval` command.

## How do I find the keystroke name for a key combination?

Run the `describe-key` command. This opens a special buffer which shows the keystroke name for any key you press. Press `escape` to exit this mode.

## Can I use Vim keybindings?

Yes. Run the command `vi-on`. To make this setting permanent add the following to your init file. (TBD)

## How do I change keybindings for Vim normal and insert modes?

# Themes 

## How do I change my theme?

# Editing

## How do I configure tabs and tab width?

## Can I disable autocompletion within comments?

# Extending

## Can I add hooks to events, e.g., calling a function when saving a file or entering a mode?

