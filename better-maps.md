# How to use Better Maps

One live map in the corner of your screen, with a toolbar to pick what it shows. This page is for version 0.1.0.3. Get the mod from the [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3863623641).

It needs Timberborn 1.1.2.9 or newer and no other mod. It saves nothing in your settlement, so you can add or remove it at any time.

- [For players](#for-players)
- [For modders: add your own map](#for-modders-add-your-own-map)

## For players

### Pick a map

The button at the map's outer corner opens a toolbar with every map. Press it again to fold the toolbar.

| Map | What it shows |
|---|---|
| Town | Ground, water, paths, buildings and plants, seen from above |
| Water depth | How deep the water is, up to 8 tiles and more |
| Badwater | How bad the water is, and which ground is contaminated |
| Moist soil | Where crops and trees can grow |

Other mods can add more maps to the same toolbar.

If you have [eMka's Minimap](https://steamcommunity.com/sharedfiles/filedetails/?id=3374011054), Better Maps takes it as its default map: **Town** then shows Minimap's picture, in the same corner.

### Move around

- Click or drag on the small map to move the camera there.
- The white outline shows what you see now.
- **Beavers**, under the map, shows every beaver and bot as a moving dot.

### Use the big map

Press Alt+M or the button in the map's title. Drag the window to move it and its corner to resize it. The mouse wheel zooms, dragging the map looks around, and a click moves the camera.

### Keys

| Key | What it does |
|---|---|
| Alt+M | Switches between the small and the big map |
| Alt+Shift+M | Opens or closes the map |

You can change both in the game's key settings, under Better Maps.

### Settings

The gear in the map's title opens them:

- **Size**: S, M or L.
- **Corner**: left or right.
- **Minimap**: shows or hides the separate map of [eMka's Minimap](https://steamcommunity.com/sharedfiles/filedetails/?id=3374011054), if you have that mod. It is hidden at first, because Better Maps already shows its picture.

### If a map stops working

A map with an error switches itself off until the next load. The others go on. The reason is in `Player.log`, on a line with `[BetterMaps]`. The file is in `%USERPROFILE%\AppData\LocalLow\Mechanistry\Timberborn`.

## For modders: add your own map

One call gives your mod a button in the toolbar. Better Maps does the drawing, the colors, the legend, the small and the big map, zooming and the timing.

There are two ways to join:

- **Link code.** Copy the code below into your mod. Players without Better Maps notice nothing. It covers the map itself and buttons under it.
- **Direct use.** Reference `TimberbornBetterMaps.dll` with `Private="false"` and list `LocalAI.TimberbornBetterMaps` in `RequiredMods`. This adds dots, arrows, lines, an info line and more. The DLL is in the mod's Workshop folder, `steamapps/workshop/content/1062090/3863623641`.

Call from `Load()` of a game-context singleton. The map goes away by itself when the player leaves the town.

### Link code

<details>
<summary>BetterMapsLink.cs</summary>

```csharp
// Copy this one file into your mod to put a live map on Better Maps without needing it to be installed.
// Every call does nothing when the player doesn't have it. No reference, no RequiredMods entry.
// Free to use and change (MIT). Change the namespace to your own.
//
//    public void Load()   // a game-context singleton of yours
//    {
//        BetterMapsLink.AddMap("MyMod.Growth", "My Mod", "Growth", icon,
//            value: tile => growth[tile.x + tile.y * width],   // 0 to 1, or -1 for nothing on this tile
//            version: () => growthVersion);                    // changes when the values do
//    }
//
// Marks on the map (dots, arrows, lines) and more settings need a direct reference, see "Direct use".
using System;
using System.Linq;
using System.Reflection;
using UnityEngine;

namespace YourMod
{
    internal static class BetterMapsLink
    {
        private static readonly Type Api = AppDomain.CurrentDomain.GetAssemblies()
            .FirstOrDefault(assembly => assembly.GetName().Name == "TimberbornBetterMaps")?.GetType("TimberbornBetterMaps.Maps");

        internal static bool Installed => Api != null;

        // 0 when it is not installed.
        internal static int Version => Api == null ? 0 : (int)Api.GetField("ApiVersion").GetValue(null);

        // colors: from the value 0 to the value 1, two or more; null = blue, yellow, red.
        internal static void AddMap(string id, string group, string name, Sprite icon, Func<Vector2Int, float> value, Func<int> version = null,
            float refreshSeconds = 1f, Color[] colors = null, string lowText = null, string highText = null, int order = 100) =>
            Call(nameof(AddMap), id, group, name, icon, value, version, refreshSeconds, colors, lowText, highText, order);

        // A button under the map. Add the map first.
        internal static void AddOption(string mapId, string text, string tooltip, Func<bool> isOn, Action click) =>
            Call(nameof(AddOption), mapId, text, tooltip, isOn, click);

        internal static void Remove(string id) => Call(nameof(Remove), id);

        internal static void Refresh(string id) => Call(nameof(Refresh), id);

        internal static void Show(string id, bool big = false) => Call(nameof(Show), id, big);

        private static void Call(string method, params object[] arguments)
        {
            if (Api == null) return;
            try { Api.GetMethod(method, BindingFlags.Public | BindingFlags.Static).Invoke(null, arguments); }
            catch (Exception e) { Debug.LogWarning("Better Maps: " + method + " failed. " + (e.InnerException ?? e)); }
        }
    }
}
```

</details>

### Direct use

```csharp
Maps.Add(new LiveMap("MyMod.Growth", "My Mod", "Growth", tile => growth[tile.x + tile.y * width])
{
    Icon = icon,
    Version = () => growthVersion,
    LowText = "Planted",
    HighText = "Ready",
}.AddOption("Trees only", "Leaves out crops", () => treesOnly, () => treesOnly = !treesOnly));
```

| Setting | What it does | Default |
|---|---|---|
| value (last argument) | 0 to 1 for the colors from first to last, below 0 for nothing. Asked for every tile of a drawing | needed |
| `Prepare` | runs before each drawing, for example to find the highest value | none |
| `Version` | a number that changes with the values; no change means no drawing | draws every time |
| `RefreshSeconds` | shortest time between two drawings | 1 |
| `Colors` | `new MapColors(from, ..., to)`; the alpha of a color is how much it hides the town | blue, yellow, red |
| `LowText`, `HighText` | ends of the legend | no legend |
| `Info` | a line under the legend, asked for after each drawing | none |
| `Marks`, `MarksSeconds` | dots, arrows, lines and rings in tile coordinates; `marks.Big` tells the big map | none, 0.25 |
| `Available` | false hides the button, for example for the other faction. Asked every 2 seconds | shown |
| `OnScreen` | true when the map appears, false when it leaves. Runs before the first `Prepare` | none |
| `Icon`, `Description`, `Order` | the button's picture, tooltip and place in your group | first two letters, none, 100 |

`Maps.Refresh(id)` draws at once, `Maps.Show(id, big)` opens a map, `Maps.Remove(id)` takes it away. `Maps.Current` is the map on screen.

### Good to know

- Everything runs on the main thread, and only while your map is on screen.
- A drawing is spread over several frames. Copy values in `Prepare` if they must not change halfway.
- The value function runs once per tile, 65,536 times on a 256 x 256 map. Keep it to a lookup.
- Code that throws switches off your map only. The reason is in `Player.log` after `[BetterMaps]`.
