# Microwave

An adjustable compact microwave oven for Blender, with a door that opens, a glass plate that turns and a clock you can set.

![Three microwaves: a white one, a black one with its door open and light on, and a larger silver one](images/preview.jpg)

- **The door opens and the plate turns,** and both can be animated
- **A working display:** set any time or cooking time
- **Adjustable:** size, three colours, three digit colours, light, dirty glass and wear
- **A cord** that lies on the floor or reaches a wall socket
- **Every piece is separate:** cabinet, case, door, buttons, digits, plate, ring, screws and cord
- **Three detail levels:** for 4K close-ups, normal shots and backgrounds, built when you need them
- **CC0:** free for anything, with no credit needed

## Quick start

The parts and materials come from other repositories, so those folders have to sit beside this one. This gets everything, at the right versions:

```
git clone https://github.com/StoryUniverseStudio/asset-format
git clone https://github.com/StoryUniverseStudio/microwave
python3 asset-format/asset_tool.py fetch microwave
```

Then link or append the **Microwave** collection from `Microwave.blend`. It has no scripts inside.

It's 44 cm wide, 33 cm deep and 25.8 cm high (17.3 × 13 × 10.2 in), and empty. Move or turn it with the **Microwave** empty, which is under the feet.

![The open door, the glass plate and the inside light](images/open.jpg)

![The buttons and green digits](images/close-up.jpg)

 Made and tested in Blender 5.3. Older versions haven't been tested.

## Changing it

Open `Microwave.blend`, select the **Microwave** empty and change its custom properties:

| Setting | What it does | Range |
|---|---|---|
| Width, Depth, Height | The size, with the door and feet | 0.40 to 0.60 m, 0.30 to 0.50 m, 0.24 to 0.36 m |
| Door open | Turns the door on its hinge, at the left | 0 to 110° |
| Plate turned | Turns the glass plate | -10 to 10 full turns |
| Light | The lamp inside. Turn it on when the door is open or food is cooking | 0 or 1 |
| Left number, Right number | The time, or the minutes and seconds left | 0 to 99, 0 to 59 |
| Display on | On or off | 0 or 1 |
| Digit colour | The colour of the lights | 0 green, 1 blue, 2 red |
| Colour | The case and front | 0 white, 1 black, 2 silver |
| Dirty glass | Dust and smears on the door window and plate | 0 or 1 |
| Wear | Chips, scratches and rubbed edges | 0 to 1 |
| Power cord | Where the cord goes | 0 none, 1 on the floor, 2 to a socket |
| Above the floor | How high the microwave stands, so that the cord can reach down | 0 to 1.6 m |
| Cord reach, Wall, Socket height | How far the cord goes, how far away the wall is, and how high the socket is | 0.25 to 1.5 m, 0.07 to 0.6 m, 0.2 to 1.2 m |

- **The light doesn't follow the door.** Set both.
- **It needs about 9 cm behind it** for the cord.
- **Food is separate.** The top of the plate is 48.6 mm above the bottom of the feet.

## Where the design comes from

It's a common compact microwave. The size is close to current 0.7 cu ft ovens, such as [this one](https://www.bestbuy.com/site/ge-0-7-cu-ft-countertop-microwave-with-convenience-cooking-controls-stainless-steel/2025045.p) and [this one](https://www.midea.com/ca/microwaves/countertop-microwaves/compact-microwave-oven.mmc07b11abbc), which also has a 10 in plate. The 2000s look is an estimate, and it isn't a copy of any maker's oven.

## What it's made from

| Part | Repository |
|---|---|
| Cabinet, case and door | [Microwave body](https://github.com/StoryUniverseStudio/microwave-body) |
| Buttons | [Microwave keypad](https://github.com/StoryUniverseStudio/microwave-keypad) |
| Digits | [Digit display](https://github.com/StoryUniverseStudio/digit-display) |
| Glass plate and ring | [Microwave turntable](https://github.com/StoryUniverseStudio/microwave-turntable) |
| Screws and cord collar | [Metal fastener](https://github.com/StoryUniverseStudio/metal-fastener) |
| Cord | [Power cord](https://github.com/StoryUniverseStudio/power-cord) |
| Metal paint | [Powder coat](https://github.com/StoryUniverseStudio/powder-coat) |
| Plastic | [Plastic](https://github.com/StoryUniverseStudio/plastic) |
| Mesh in the door | [Perforated metal](https://github.com/StoryUniverseStudio/perforated-metal) |
| Glass | [Window glass](https://github.com/StoryUniverseStudio/window-glass) |
| Lights and display window | [LED display](https://github.com/StoryUniverseStudio/led-display) |
| Lamp | [Light cover](https://github.com/StoryUniverseStudio/light-cover) |
| Back and screws | [Zinc-plated steel](https://github.com/StoryUniverseStudio/zinc-plated-steel) |

## Rebuilding it

You only need this if you change the design. Everything is described in one file, `Microwave.json`, which lists its settings, its parts and where each piece goes. There are no scripts here. The shared compiler in [asset-format](https://github.com/StoryUniverseStudio/asset-format) builds the Blender files from it:

```
python3 asset-format/asset_tool.py fetch microwave --build
blender -b --factory-startup --python-exit-code 1 -P asset-format/compile.py -- "microwave/Microwave.json" --make adjustable
```

## Ready-made versions

These are plain meshes that can't be adjusted, for finished scenes. They aren't stored here. Build one with `--make`, such as `--make "Microwave:Standard"`, or leave out `--make` to build everything.

| Microwave | What's different |
|---|---|
| Microwave | White, with green digits |
| Microwave black | Black, with blue digits |
| Microwave large | Silver, 52 × 42 × 31 cm |

How recipes work is explained in [RECIPES.md](https://github.com/StoryUniverseStudio/asset-format/blob/main/RECIPES.md).

Notes for AI agents are in [AGENTS.md](AGENTS.md). The version and other details are in [asset.json](asset.json), in a [format](https://github.com/StoryUniverseStudio/asset-format) that programs can read.

## Textures

None. Nothing here uses any image files.

## Made with AI assistance

This was made with AI assistance, using **Claude Opus 5.6** by [Anthropic](https://www.anthropic.com/) (model ID `claude-opus-5-6`) in [Claude Code](https://claude.com/claude-code).

- **What the AI did:** wrote the recipe and the program that builds it, rendered the previews and wrote this readme.
- **What a person did:** directed the work, set the quality target and reviewed the results.

## Licence

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). You can copy, change and use this for anything, including commercial work, without asking or giving credit. The full text is in [LICENSE](LICENSE).

## Versions

- **1.0.1:** uses the newest parts, whose flat faces now look flat at Background. Hero and Standard are the same as before
- **1.0.0:** first version
