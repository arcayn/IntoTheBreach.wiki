Based off [AUTOMATIC's Mech sprite loader](https://github.com/AUTOMATIC1111/IntoTheBreachLua/wiki/Squad-sprite-loader)

Put this code in your init.lua's `init` function, and the `vek_sprite_auto.lua` file in your mod's `scripts` folder.

Before making your own vek sprites, see how they are made by unpacking the game's resource.dat

```lua
require(self.scriptPath.."vek_sprite_auto")(self, {
    {
        Name = "ExampleVek",
        Filename = "example_vek",
        Path = "units", 
        ResourcePath = "units/aliens",
        
        Height = 4,
        Default =           { PosX = -19, PosY = -14 },
        Animated =          { PosX = -19, PosY = -14, NumFrames = 4 },
        Submerged =         { PosX = -17, PosY = -4 },
        Emerge =            { PosX = -17, PosY = -2 },
        Death =             { },
    },
    {
        Name = "ExampleVekTwo",
        Filename = "example_vek_two",
        
        Default =           { PosX = -19, PosY = -14 },
        Animated =          { PosX = -19, PosY = -14, NumFrames = 4 },
        Submerged =         { PosX = -17, PosY = -4 },
        Emerge =            { PosX = -17, PosY = -2 },
        Death =             { },
    },
})
```

Add declarations for every Vek to be added. The fields are as follows:
* `Name` - The name of the animation when it is added. Use this name when creating your pawn object in the `Image` field
* `Filename` - The name of the base file of the vek in the mod filesystem
* `Path` - The path to the base file of the vek in the mod filesystem. Defaults to `"units"` if omitted
* `ResourcePath` - Where the sprite images should be added to the game resources. Defaults to `"units/aliens"` if omitted
* `Height` - The height of the default sprite on the Vek spritesheet (look at some of the vanilla spritesheets to see what I'm taking about. The sprite on the bottom is Height = 1, and it ascends as you go up the sheet). Defaults to `3` if omitted
* `Default`, `Animated`, `Submerged`, `Emerge`, `Death` - Animation declarations for each state of the vek. You can specify anything you would be able to specify in any other animation declaration e.g. `Height`, `PosX`, `PosY` and `NumFrames`. Each animation requires files named `filename.png`, `filenamea.png`, `filename_Bw.png`, `filename_emerge.png` and `filename_death.png` respectively in your `Path` defined directory.

Please note that, without any extras defined within the table corresponding to the animations, all Animations apart from `Emerge` and `Death` will have these properties:

`{ PosX = -19, PosY = -4, Loop = true, Time = 0.3 }`

`Death` will have these properties:

`{ PosX = -19, PosY = -4, Loop = false, Time = 0.14, NumFrames = 8 }`

And `Emerge` will have these properties

`{ NumFrames = 10, PosX = -24, PosY = 0, Loop = false, Time = 0.15, Sound = "/enemy/shared/crawl_out" }`

