# How to use Better Maps

One live map in the corner of your screen, with a toolbar to pick what it shows. This page is for version 0.3.0.1. Get the mod from the [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3863623641) or [mod.io](https://mod.io/g/timberborn/m/better-maps).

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

Other mods can add more maps to the same toolbar. A map can also show something other than the town, such as a river. Rest the mouse on a place there to read about it, and click it if its mod offers that. The wheel zooms on the big map.

If you have [eMka's Minimap](https://steamcommunity.com/sharedfiles/filedetails/?id=3374011054), Better Maps takes it as its default map: **Town** then shows Minimap's picture, and its tooltip says so.

### Move around

- Click or drag on the small map to move the camera there.
- The white outline shows what you see now.
- **Beavers**, under the map, shows every beaver and bot as a moving dot.

### Use the big map

Press Alt+M or the button in the map's title. It opens in the middle of the screen. Drag the window to move it and its corner to resize it. The mouse wheel zooms, dragging the map looks around, and a click moves the camera.

### Keys

| Key | What it does |
|---|---|
| Alt+M | Switches between the small and the big map |
| Alt+Shift+M | Opens or closes the map |

Both are in the game's key settings, under Better Maps.

### Settings

The gear in the map's title opens them:

- **Size**: S, M or L.
- **Corner**: left or right.
- **Maps**: shows or hides the button of each map, and moves it up or down.
- **Colors**: gives the map on screen your own colors, or a ready scale.
- **Drawing**: maps are drawn on a separate thread, so the game doesn't wait for them. If a map looks wrong, choose **With the game**.
- **Minimap**: shows or hides the separate map of [eMka's Minimap](https://steamcommunity.com/sharedfiles/filedetails/?id=3374011054), if you have that mod. It is hidden at first, because Better Maps already shows its picture.

**Reset** undoes your changes to the maps or to the colors. Mods that add maps can put their own switches here too.

### If a map stops working

A map with an error switches itself off until the next load. The others go on. The reason is in `Player.log`, on a line with `[BetterMaps]`. The file is in `%USERPROFILE%\AppData\LocalLow\Mechanistry\Timberborn`.

## For modders: add your own map

One file or one call gives your mod a button in the map toolbar. Better Maps does the drawing, the colors, the legend, the small and the big map, zooming and the timing.

### Three ways to join

- **A file, no code.** For a map that shows where certain buildings stand, each kind in its own color. See below. Without Better Maps the game ignores the file, apart from one line in `Player.log`.
- **Link code.** Copy the code below into your mod. Players without Better Maps notice nothing. It covers the map itself, a map that isn't the town, buttons under it and switches under the gear.
- **Direct.** Reference `TimberbornBetterMaps.dll` (`Private="false"`) and list `LocalAI.TimberbornBetterMaps` in `RequiredMods`. This adds dots, arrows, lines, an info line and more. The DLL is in the mod's Workshop folder, `steamapps/workshop/content/1062090/3863623641`.

Call from `Load()` of a game-context singleton. The map goes away by itself when the player leaves the town.

### A map from a file

Put one file per map in your mod, for example `Blueprints/LiveMaps/LiveMap.MyMod.Homes.blueprint.json`:

```json
{
  "LiveMapSpec": {
    "Id": "MyMod.Homes",
    "Group": "My Mod",
    "NameLocKey": "MyMod.HomesMap",
    "DescriptionLocKey": "MyMod.HomesMapTip",
    "Icon": "Sprites/MyMod/HomesMap",
    "Order": 1,
    "Entries": [
      { "LabelLocKey": "ToolGroups.Housing", "Color": "#F0861E", "Buildings": [ "Lodge.*", "Barrack.*", "MyHouse.Folktails" ] },
      { "LabelLocKey": "ToolGroups.Storage", "Color": "#2F6FEB", "Buildings": [ "SmallWarehouse.*" ] }
    ]
  }
}
```

- `Buildings` holds template names, as in `TemplateSpec`. A `*` at the end stands for anything, so `Lodge.*` covers every faction. Names that don't exist do nothing.
- A building named twice belongs to the first entry. Where two stand above each other, the higher one shows.
- Only finished buildings count. The map changes when one is finished or removed.
- `NameLocKey`, `DescriptionLocKey` and `LabelLocKey` are keys of your texts or of the game's. `DescriptionLocKey` and `Icon` may be left out.
- A file with a mistake is left out. The reason is in `Player.log` after `[BetterMaps]`.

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
// For a map of something other than the town, see AddGround. Marks on a map of the town and more settings need a direct reference, see "Direct use".
using System;
using System.Collections.Generic;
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

        // A map with its own ground, `width` by `height` in units of your choice, x to the right and y up. `draw` puts everything
        // on it and is asked again when `version` changes, or every quarter of a second without one. colors and colorNames make
        // the legend, one name per color. Better Maps 0.3 or newer; with an older one nothing happens.
        internal static void AddGround(string id, string group, string name, Sprite icon, int width, int height, Action<BetterMapsPen> draw, Func<int> version = null, Func<string> info = null,
            Color? ground = null, Color[] colors = null, string[] colorNames = null, int order = 100, Func<bool> available = null, Action<bool> onScreen = null)
        {
            if (Version < 3) return;
            BetterMapsPen pen = null;
            Action<object> drawn = marks =>
            {
                if (pen == null || !pen.Holds(marks)) pen = new BetterMapsPen(marks);
                draw(pen);
            };
            Call(nameof(AddGround), id, group, name, icon, width, height, drawn, version, info, ground ?? new Color(0.05f, 0.07f, 0.06f), colors, colorNames, order, available, onScreen);
        }

        // A button under the map. Add the map first.
        internal static void AddOption(string mapId, string text, string tooltip, Func<bool> isOn, Action click) =>
            Call(nameof(AddOption), mapId, text, tooltip, isOn, click);

        // An on/off switch of your mod under the gear of the map. Better Maps 0.2.2 or newer.
        internal static void AddSetting(string group, string text, string tooltip, Func<bool> isOn, Action click, Func<bool> enabled = null)
        {
            if (Version >= 2) Call(nameof(AddSetting), group, text, tooltip, isOn, click, enabled);
        }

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

    // What a map with its own ground is drawn with. Places are in units of the ground, sizes in pixels unless said otherwise.
    // From bottom to top: bands, lines, rings, arrows, spots, dots, texts. The numbers after the color are the usual sizes.
    internal sealed class BetterMapsPen
    {
        private readonly object _marks;
        private readonly Func<bool> _big;
        private readonly Action<IEnumerable<Vector2>, Color, float> _band;
        private readonly Action<Vector2, Vector2, Color, float> _line;
        private readonly Action<Vector2, Color, float> _ring, _dot;
        private readonly Action<Vector2, float, float, bool> _arrow;
        private readonly Action<Vector2, Color, float, string, Action> _spot;
        private readonly Action<Vector2, string, Color, float, float> _text;

        internal BetterMapsPen(object marks)
        {
            _marks = marks;
            _big = Get<Func<bool>>("get_Big");
            _band = Get<Action<IEnumerable<Vector2>, Color, float>>("Band");
            _line = Get<Action<Vector2, Vector2, Color, float>>("Line");
            _ring = Get<Action<Vector2, Color, float>>("Ring");
            _dot = Get<Action<Vector2, Color, float>>("Dot");
            _arrow = Get<Action<Vector2, float, float, bool>>("Arrow");
            _spot = Get<Action<Vector2, Color, float, string, Action>>("Spot");
            _text = Get<Action<Vector2, string, Color, float, float>>("Text");
        }

        private T Get<T>(string name) where T : Delegate => (T)Delegate.CreateDelegate(typeof(T), _marks, _marks.GetType().GetMethod(name));

        internal bool Holds(object marks) => ReferenceEquals(marks, _marks);

        // True on the big map, where names have room.
        internal bool Big => _big();
        // A bent band, such as a river; the width is in units of the ground.
        internal void Band(IEnumerable<Vector2> points, Color color, float width) => _band(points, color, width);
        internal void Line(Vector2 from, Vector2 to, Color color, float width = 2f) => _line(from, to, color, width);
        internal void Ring(Vector2 at, Color color, float size = 8f) => _ring(at, color, size);
        internal void Dot(Vector2 at, Color color, float size = 4f) => _dot(at, color, size);
        // Angle in radians, 0 = right, a quarter turn = up. Length from the middle to the tip, in units of the ground.
        internal void Arrow(Vector2 at, float angle, float length, bool twoWay = false) => _arrow(at, angle, length, twoWay);
        // A round place with its own tooltip and, if given, its own click.
        internal void Spot(Vector2 at, Color color, float size = 12f, string tooltip = null, Action click = null) => _spot(at, color, size, tooltip, click);
        // Words with their middle at the place, or `below` pixels under it.
        internal void Text(Vector2 at, string text, Color color, float size = 12f, float below = 0f) => _text(at, text, color, size, below);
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
| `AnyThread` | true draws your map on another thread, so it takes no time from the game. The value may then only read plain arrays and numbers that you change in `Prepare` and nowhere else: `Prepare` runs on the main thread and never while a drawing reads them. Nothing of Unity or of the game's objects. From `Maps.ApiVersion` 2 | false |
| `Prepare` | runs before each drawing, for example to find the highest value | none |
| `Version` | a number that changes with the values; no change means no drawing | draws every time |
| `RefreshSeconds` | shortest time between two drawings | 1 |
| `Colors` | `new MapColors(from, ..., to)`; the alpha of a color is how much it hides the town | blue, yellow, red |
| `ColorNames` | one name per color, for kinds instead of amounts: the legend shows each color with its name. For n colors the values are 0, 1/(n-1) ... 1. From `Maps.ApiVersion` 2 | none |
| `LowText`, `HighText` | ends of the legend | no legend |
| `Info` | a line under the legend, asked for after each drawing | none |
| `Marks`, `MarksSeconds` | dots, arrows, lines and rings in tile coordinates; `marks.Big` tells the big map | none, 0.25 |
| `Available` | false hides the button, for example for the other faction. Asked every 2 seconds | shown |
| `OnScreen` | true when the map appears, false when it leaves. Runs before the first `Prepare` | none |
| `Icon`, `Description`, `Order` | the button's picture, tooltip and place in your group | first two letters, none, 100 |

`Maps.Refresh(id)` draws at once, `Maps.Show(id, big)` opens a map, `Maps.Remove(id)` takes it away. `Maps.Current` is the map on screen.

### A map that isn't the town

For a river, a tech tree or anything else with places on it. You choose a ground, for example 120 wide and 60 high, x to the right and y up, and draw on it with a pen. From `Maps.ApiVersion` 3.

```csharp
if (BetterMapsLink.Version >= 3)
    BetterMapsLink.AddGround("MyMod.River", "My Mod", "River", icon, 120, 60, pen =>
    {
        pen.Band(course, water, 5f);
        foreach (var place in places)
        {
            pen.Spot(place.At, place.Color, 12f, place.Name + "\n<b>Click</b> to open it", () => Open(place));
            if (pen.Big) pen.Text(place.At, place.Name, Color.white, below: 14f);
        }
    }, version: () => riverVersion, ground: darkGreen, colors: kinds, colorNames: kindNames);
```

With a direct reference it is `Maps.Add(new LiveMap("MyMod.River", "My Mod", "River", new Vector2Int(120, 60), pen => ...))`. `Ground` is the color behind everything; `Colors` with `ColorNames` only make the legend.

From bottom to top, whatever the order of your calls:

| Call | What it draws |
|---|---|
| `Band(points, color, width)` | a bent band through the points. `width` is in units of your ground, so it grows with the zoom |
| `Line`, `Ring`, `Arrow` | as on a town map, in pixels |
| `Spot(at, color, size, tooltip, click)` | a round place with an edge, in pixels. The tooltip may have several lines and `<b>`; both it and the click may be left out |
| `Dot(at, color, size)` | above the places, for what moves |
| `Text(at, text, color, size, below)` | words with their middle at the place, or `below` pixels under it. At most 500 |

- `Version` is asked 4 times a second (`MarksSeconds`) and only while your map is on screen. The pen is only called when it changed, when the map changes its size, or after `Refresh`. Without a `Version` it draws every time.
- `pen.Big` tells the big map. Leave names out on the small one: the tooltips are there too.
- The player can zoom in to 8 times. The town's picture, the beavers, the camera's outline and the colors under the gear are not there on such a map, and a click doesn't move the camera.
- `Band`, `Spot` and `Text` also work in `Marks` of a town map.

### Your settings under the gear

```csharp
Maps.AddSetting("My Mod", "Count bots", "Bots count as beavers", () => countBots, () => countBots = !countBots, () => counting);
```

Each call adds one on/off switch. They stand in a part with your mod's name, which is open at once when the player presses the gear on one of your maps. Use the same name as your maps' `Group`.

- Keep and save the state yourself. The switch is read again every second, so it can also be in your own window.
- The last argument is optional: false grays the switch out, for example while another one is off.
- After a click your map is drawn again. A switch that throws goes away until the next load; the reason is in `Player.log`.
- It is also in the link code. From `Maps.ApiVersion` 2.

### Good to know

- Players can hide and reorder the buttons and give your map their own colors. Your `Colors` stay as you set them. If you change the number of colors, a player's own colors for that map no longer count.
- Your code runs only while your map is on screen, and on the main thread, except the value function of a map with `AnyThread`. Maps from a file always draw on another thread.
- If a drawing fails on the other thread, Better Maps tries it on the main thread before it switches your map off.
- A drawing is spread over several frames. Copy values in `Prepare` if they must not change halfway.
- The value function runs once per tile, 65,536 times on a 256 x 256 map. Keep it to a lookup.
- Code that throws switches off your map only. The reason is in `Player.log` after `[BetterMaps]`.
