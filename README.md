# Metapoic94's Timberborn mods

Mods for [Timberborn](https://store.steampowered.com/app/1062090/Timberborn/) 1.1.2.9 and later. This page lists every one with its status:

- **[Public](#public)**: you can install it now from the Steam Workshop, one by one or as [the whole collection](https://steamcommunity.com/sharedfiles/filedetails/?id=3859524810). Most public mods have their own repository with their code.
- **[Coming next](#coming-next)**: being tested, so you can't install it yet.
- **[On hold](#on-hold)**: paused for now.

## Public

| Mod | What it does | Needs | Status |
|---|---|---|---|
| [Speed Load](#speed-load) | Big saves load faster | Harmony, Mod Settings | Public, update coming |
| [Settlement Stats](#settlement-stats) | More filters, sorting and tabs in Manage settlement | Harmony, [Better Statistics](#better-statistics) | Public, update coming |
| [Better Statistics](#better-statistics) | Every tab, search, filters and sorting in Manage settlement | Harmony | Public, update coming |
| [Better Toolbar](#better-toolbar) | Search, hide, reorder and pin buildings | Harmony | Public, update coming |
| [Better Maps](#better-maps) | A live map in the corner, with a toolbar of maps | Nothing | Public, update coming |
| [Attached Storage](#attached-storage) | Storage that serves only the building it touches | Harmony | Public, update coming |
| [Decor and Leisure](#decor-and-leisure) | 71 decoration, plant and leisure buildings | Nothing | Public, update coming |
| [Houses and Decorations](#houses-and-decorations) | Decorations for walls and windows, and new houses | Harmony | Public |
| [New Stairs](#new-stairs) | Nine stairs that stack | Nothing | Public, update coming |
| [Reinforced Dams](#reinforced-dams) | Dams, levees and dirt walls up to 5 blocks high | Harmony | Public, update coming |

### Performance

#### Speed Load

Formerly Load Speed. Does the slow steps of the load in a faster way, so you get the same settlement sooner. Saves are also written in the background. Every fix has its own switch, and the mod stores nothing in your save.

On one save with 2,300 beavers and more than 150 mods, loading took 384 s with version 0.8.1 (one start) and about 145 s with 0.17.8 (two starts, same PC). Peak memory while loading fell from about 23 GB with 0.14.0 to about 17 GB. That city is far bigger than most, and small saves gain less.

[Code and full details](https://github.com/IsaacMujica/timberborn-load-speed) · [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3859495381)

### Interface

#### Settlement Stats

Adds search and filters for goods, buildings and workers, plus three tabs: where each good is made and used, the state of every power network, and all your automation in one list. Each part can be switched off.

![The Good flow tab, listing the buildings that hold, use and make each good](pictures/settlement-stats.jpg)

[Code and full details](https://github.com/IsaacMujica/timberborn-settlement-stats) · [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3859468445)

#### Better Statistics

Puts every tab of the Manage settlement window in sight, with search, filters and sorting in one place and your own colors. Other mods can add to every part of the window.

[Code and full details](https://github.com/IsaacMujica/timberborn-better-statistics) · [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3863612334)

#### Better Toolbar

Hide what you don't use, pin favorites, drag buildings into your own order, and search from a quick bar. Your layout is kept for all saves.

![The quick bar: favorites, search and recent tools above the toolbar](pictures/better-toolbar.gif)

[Code and full details](https://github.com/IsaacMujica/timberborn-better-toolbar) · [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3860876701)

#### Better Maps

One live map in the corner of your screen: the town from above, water depth, badwater or moist soil. Make it big for a closer look, or fold it away. Other mods can add their own live maps to it.

[How to use it, and how to add your own map](better-maps.md) · [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3863623641)

### Buildings

#### Attached Storage

Tanks, crates, racks and cisterns that sit beside, under or on top of a workshop and stock only that workshop. Storage can also hold what the building makes, so it keeps working when its own room is full. Safe to remove from a save.

[Code and full details](https://github.com/IsaacMujica/timberborn-attached-storage) · [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3860053034)

#### Decor and Leisure

Hot springs, a Ferris wheel, great trees, roofs, walls, dams and more, each with a Folktails and an Iron Teeth model. They use the needs the game already has. Safe to remove from a save.

![Dams and garden deck in the Folktails and Iron Teeth styles](pictures/decor-and-leisure.jpg)

[Code and full details](https://github.com/IsaacMujica/timberborn-decor-and-leisure) · [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3860155030)

#### Houses and Decorations

48 decorations for walls, windows and doors, and four new houses, for each faction in its own style. Pick a design from pictures while you place it, and change it later for free. Safe to remove from a save.

[Code and full details](https://github.com/IsaacMujica/timberborn-houses-and-decorations) · [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3864797175)

#### New Stairs

Nine stairs where every piece ends where the next one starts, so you need no platforms in between. Each has its own Folktails and Iron Teeth model.

[Code and full details](https://github.com/IsaacMujica/timberborn-new-stairs) · [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3862696113)

#### Reinforced Dams

Dams, levees and dirt walls that are 2, 3 or 5 blocks high and up to 5 wide, in one piece. Build a tall wall with one click, or strengthen a dam you already have without tearing down what stands on it. Its code comes here with the next version.

[Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3862721218)

## Coming next

These are being tested. They aren't on the Steam Workshop yet, and details can still change.

| Mod | What it is for |
|---|---|
| **For players** | |
| Speed Timberborn | Quicker path finding for beavers in big towns |
| Better Beavers | Job hats and more variety in fur, paws and tails |
| Better Animations | Doors that open when a beaver comes and close behind it |
| Better Automations | A tab in Manage settlement with all your automation |
| Better Districts | Help with starting a new district ([how to use it](better-districts.md)) |
| Better Heat Map | Maps of where beavers walk and how long their trips take |
| Better Mods Window | Search, filters and sorting in the game's Mods window |
| Beaver Library | Libraries where beavers learn, and schools for kits |
| Hearth & Harvest | A kitchen and a hall for each faction, with late-game food |
| Grand Kitchen | A late-game kitchen for each faction, an add-on to Hearth & Harvest |
| House Paint | Beavers make paint and paint their homes |
| Hooman Ruins | Ruined human buildings for your town and your own maps |
| Last Farewell | Care for elders, and a goodbye when a beaver dies |
| Beaver Commerce | Trade with towns beyond the map |
| Beaver Engineering | Late-game electricity |
| **For modders** | |
| Package Beaver | A shared way for mods to change beavers |
| Package Animation | Moving parts for buildings, from a blueprint file |

## On hold

| Mod | What it is for |
|---|---|
| Package Building | For modders: extra options for buildings, from a blueprint file |
| Package Liquid | For modders: new liquids that really flow ([code, guide and samples](https://github.com/IsaacMujica/timberborn-package-liquid)) |
| Tar Works | Tar as a new liquid, and what you can make from it |

## Found a problem?

Post in the Discussions tab of that mod's Workshop page and attach your full log. Each mod's page here explains how to find it.

## About

- Made with the help of AI: AI tools were used to write, test and document these mods.
- These are fan-made mods. They are not made or endorsed by Mechanistry.
- The repositories contain no game files. To build a mod you need your own copy of Timberborn.
