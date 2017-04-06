# Configuration

## How do I change my theme?

Press `alt_x` to open the command line and type `set theme=` to see the list of available themes. Select one and press `enter`. 

This `theme` setting directly corresponds to the variable `howl.config.theme`, which can be accessed programmatically in your init file. The same applies for every other setting available via the `set` command.

## Where is my init file?

The init config file is located in `~/.howl/` and called either `init.moon` or `init.lua`, depending on which language you prefer. The init file is loaded and executed every time Howl is started.

## How can I permanently save my settings modified by the `set` command?

Option 1: Run the `save-config` command. This saves *all* current global settings into `~/.howl/system/config.lua`. Note that this is **not** your init file and not meant to be edited by hand. The `config.lua` file is automatically loaded on restarts and is overridden by any settings in your init file.

Option 2: Add code like the following to your init file:

```moon
howl.config.theme = 'Monokai'
```

The `theme` configuration variable is specified above. To see a list of all available variables, run the `set` command.

# What are all the configuration variables available?

To see a list of all variables, press `alt_x` to open the command line and type `set ` (with trailing space). This shows a completion list of all variables with descriptions ([screenshot](http://howl.io/images/screenshots/monokai/configuration.png)).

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

Yes. Run the command `vi-on`. To make this setting permanent add the following to your init file:

```
howl.signal.connect(`app-ready`, function() { howl.command.vi_on() })
```

# Editing

## How do I configure the tab width?

The indentation is specified by the `indent` configuration variable. To set it to any value, say 4, run `set indent@global=4`.

## Can I disable autocompletion within comments?

Yes. Use the configuration variable `completion_skip_auto_within` which is a comma separated list of styles. To disable completion within comments use `set completion_skip_auto_within@global=comment`.

# Extending

## How can I add hooks to events, e.g., calling a function when saving a file or entering a mode?

Hooks are defined using the `howl.signal` module. Here is an example that prints a message every time a file is saved:

```
howl.signal.connect('buffer-saved', function(buffer) {print('saved a buffer')})
```

The list of all available signals can be seen by running the `describe-signal` command.