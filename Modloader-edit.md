# mod_loader.lua

This is a small edit which I have made to Cyberboy2000's modloader. To use it, install his modloader and replace the `mod_loader.lua` file in the `scripts/mod_loader directory` with the one in this repo.

It allows for the use of a new property of mods which will hard reject mod installation if mods with specified IDs are not found. People tend to not always read documentation, and installing mods without other prerequisite mods can cause irretrievable damage to the game's cache or player save files. No aspect of the mod will be loaded if it is hard rejected, nor will it be initialized. To use it, add a new attribute to the returned table of your mod's `init.lua`, which is another table called `HardReqs`. This is a list of mod ids which are required, followed by `true`. An example is below

```lua
HardReqs = { ExampleMod = true, OtherExample = true }
```

And that's it! When mods are initialized, any missing mods will be helpfully printed to the console so the user can find and install them
