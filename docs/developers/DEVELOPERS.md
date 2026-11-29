# Steventechno's Towns & Cities! Developer Guide

*How the addon is built, what every system does under the hood, and how to make your own extensions for it.*

This guide is for Lua modders, server owners who want to change things, and anyone who wants to make an expansion pack. It explains each system of Towns & Cities in terms of its data, its API and its hooks, and then walks through building an extension of your own. Players should read the [player manual](https://ffseestevanli-oss.github.io/Steventechno-s-Towns-Cities/manual.html) instead.

Written for base addon **1.2.2** (`STHC.Version`), **Games n' Fun Pack 1.27.5** (`STHC.GamesXP.Version`), **To The Urbs! 1.0.0** (`STHC.UrbsXP.Version`) and **Pictures & Community**.

> **The deeper reference lives with the code.** The addon's source folder has `ARCHITECTURE.md` (the contract every module codes against) and a `docs/` folder with one file per system (`WALLS.md`, `ROADS.md`, `OBJECT_MENUS.md` and so on). Most files also start with a comment block that lists their API. This page is the map; those files are the street-level detail. Where this page and the code disagree, the code wins.

## 1. The big picture

Towns & Cities is one Garry's Mod addon folder, `st_homeconstruct`, plus optional expansion packs that are separate addons. Everything lives under one global table, `STHC`.

- **Core** owns the files at the root of `lua/st_homeconstruct/`, the loader, the tool (`lua/weapons/gmod_tool/stools/st_homeconstruct.lua`) and the `sthc_base` entity that every built piece derives from.
- **Modules** own one folder each under `lua/st_homeconstruct/`: `walls/`, `roofs/`, `roads/`, `furnish/`, `stos/` and about forty more. Modules talk to core and to each other only through `STHC.*` tables and `STHC_*` hooks.
- **Expansion packs** are their own Workshop addons. They add folders under the same `lua/st_homeconstruct/` path (`xp_games/`, `xp_urbs/`, `xp_pictures/`), so the base loader picks them up with no change to the base addon.

The server is authoritative. A client only ever asks for something ("place this wall"); the server checks it, changes the lot's data, and the change is synced back to every client. All state that must survive a save lives in plain Lua tables (`lot.data`, or a map-wide section), never only in entities. Entities are rebuilt from that data.

### Global tables at a glance

| Table | Short name in the code | What it is |
|---|---|---|
| `STHC.Config` | `C` | sizes, limits and UI colors |
| `STHC.Lots` | `L` | the lot registry, sync, save and load |
| `STHC.Net` | `N` | net conventions and the generic action channel |
| `STHC.Client`, `STHC.Camera` | | client state: floor, wall view, camera |
| `STHC.Modes`, `STHC.Tabs`, `STHC.UI`, `STHC.Rail`, `STHC.Skin` | | the build interface |
| `STHC.Settings`, `STHC.Keys` | | the Settings window and rebindable keys |
| `STHC.Floors`, `STHC.Walls`, `STHC.Roofs`, `STHC.Stairs` | | the house-building modules |
| `STHC.Paint` | `P` | textures and the paint brush |
| `STHC.Roads`, `STHC.Fences` | | map-wide street pieces |
| `STHC.Furnish` | `F` | the furniture catalog and the Furnish hand |
| `STHC.Living`, `STHC.Outdoor` | `LV`, `O` | the addon's own drawn furniture and street pieces |
| `STHC.Cities` | `CT` | the Public Furnishings tab and its categories |
| `STHC.WallObjects` | `W` | posters, frames, curtains and other wall-hung things |
| `STHC.Interact`, `STHC.Radial` | `I` | the E radial menus |
| `STHC.Games` | `G` | games on the TV |
| `STHC.STOS` / `STOS` | | ST-OS, the working computers |
| `STHC.MP` | | per-player limits and admin unlocks |
| `STHC.Inf`, `STHC.Phys`, `STHC.SmoothCollision`, `STHC.Shading` | | Infinite Map support, collision, lighting |
| `STHC.GamesXP`, `STHC.UrbsXP`, `STHC.XPPictures` | `XP`, `UX` | the expansion packs |

## 2. Loading: how your files get run

`lua/autorun/sthc_loader.lua` runs on both realms:

1. The core files load in a fixed order: `sh_config`, `sh_core`, `sh_shading`, `sh_net`, `sh_lots`, `sh_physics`, `sv_core`, `sv_lots`, then the client files (`cl_core`, `cl_keys`, `cl_camera`, `cl_modes`, `cl_grid`, `cl_skin`, `cl_rail`, `cl_tabs`, `cl_erase`, `cl_music`, `cl_ui`).
2. Every folder in `lua/st_homeconstruct/` is a module. Folders load **alphabetically**, and GMod merges the `lua/` folders of every installed addon, so an expansion's folders sort in among the base's.
3. Inside a folder, files are routed by prefix: `sh_` shared, `sv_` server only, `cl_` client only. All `sh_` files load first, then the `sv_` and `cl_` files, each group alphabetically. Files without one of those prefixes are ignored.
4. `hook STHC_ModulesLoaded` runs on both realms once everything is in.

What that means for you:

- Core is always loaded before your module, so `STHC.*` exists at the top level of your file.
- **Name your folder so it sorts after the modules you build on.** The packs use an `xp_` prefix, which sorts after every base folder, so their top-level code can read `STHC.Living`, `STHC.Games` and the rest. A file that needs another module should still guard itself: `if not STHC.Games then return end`.
- Within your folder, use numbers or letters to order client files (`cl_stos_1_ui.lua`, `cl_stos_2_shell.lua` ...).
- Work that depends on every module (registering furniture, building catalogs) goes in `STHC_ModulesLoaded`. If your code might also run after that hook (a Lua refresh), call it directly too:

```lua
local function register() ... end
hook.Add( "STHC_ModulesLoaded", "MyPack_Register", register )
if STHC.LoadedModules and #STHC.LoadedModules > 0 then register() end
```

## 3. Units and the grid

| Config key | Value | Meaning |
|---|---|---|
| `CellSize` (= `GridSize`) | 64 | one tile |
| `FloorHeight` (= `WallHeight`) | 128 | one story |
| `MaxFloors` | 8 (up to `MaxFloorsLimit` 16) | read it live from the `sthc_max_floors` convar, never cache it |
| `WallThickness` | 8 | walls are centered on grid lines |
| `MaxWallLength` | 16 | longest single wall mesh |
| `FoundationHeight` | 16 | default raise of floor 1 |
| `ToolMode` | `"st_homeconstruct"` | the tool's mode name |

The grid is global and aligned to the world origin, so lots, roads and fences anywhere on the map line up.

- **Cell** `(cx, cy)`: cell (0,0) spans world X 0..64, Y 0..64. `STHC.WorldToCell( pos )`, `STHC.CellToWorld( cx, cy, z )` (the center), `STHC.SnapToCell( pos )`.
- **Corner** `(gx, gy)`: a grid point. Walls and fences run corner to corner. `STHC.WorldToCorner( pos )`, `STHC.CornerToWorld( gx, gy, z )`, `STHC.SnapToCorner( pos )`.
- **Keys** for sparse maps (JSON-safe strings): `STHC.CellKey( cx, cy )` gives `"3:-2"`, `STHC.EdgeKey( gx, gy, "x"|"y" )` names the one-cell edge from that corner toward +X or +Y. `ParseCellKey` and `ParseEdgeKey` read them back. Diagonal edges use `p:cx:cy` and `n:cx:cy`.
- **Floor Z**: `STHC.Lots.FloorZ( lot, floor )` = `lot.z + lot.foundation + ( floor - 1 ) * FloorHeight`. The basement is floor 0 (B1).
- **Half grid**: Shift + G snaps free placement to 32 (Furnish also has a 16 or 32 fine snap). Wall edges, floor tiles and lot data always stay on 64. `STHC.Grid.SnapSize()`, `IsHalf()`, `Snap( v )`, `FineSnap( v )`, hook `STHC_GridSizeChanged`.

> **Infinite Map:** on Meetric1's Infmap the client's coordinates are relative to the player's chunk. The grid helpers handle that. Code that turns cells into positions by hand must subtract `STHC.Inf.OX / OY` (0 on the server and on normal maps), and client positions sent to the server go through `STHC.Inf.ToWorld`. Saved data always stays in world coordinates. See [Infinite Map](#infinite-map).

## 4. Lots: the data model

A lot is an axis-aligned rectangle of cells that someone owns. Core owns the registry, ownership, sync and save; the floors module owns the foundation geometry.

```lua
lot = {
  id, owner,            -- number, SteamID64 string
  ownerEnt,             -- Player or nil
  cx, cy, w, h,         -- min cell + size in cells
  z,                    -- ground Z of the lot origin
  foundation,           -- foundation height (units)
  name,
  data = { [moduleId] = table },   -- per-module state: this IS the save format
}
```

### The rules for `lot.data`

1. Use **your folder name** as the key: `lot.data.walls`, `lot.data.furnish`, `lot.data.xp_urbs_roofs`.
2. Store **plain data only**: numbers, strings, bools, Vectors, Angles, and tables with **string keys**. Use `CellKey` / `EdgeKey` for maps. A JSON round trip turns a key like `"12"` into the number 12, so modules either prefix keys (`"f1"`, `"r3"`) or put string keys back after loading.
3. It must be **complete enough to rebuild every entity**, because save, load, undo, Move lot and the lot library all go through it.
4. After changing it on the server, call `STHC.Lots.MarkDirty( lot, moduleId )` (`"core"` for header fields). Changes are batched per tick and sent to every client, and the map is marked for autosave.

### API

Server: `STHC.Lots.Create( ply, cx1, cy1, cx2, cy2, baseZ ) -> lot | nil, err`, `Remove( id )`, `RemoveAll()`, `MarkDirty( lot, moduleId )`, `SendFull( ply )`, `SaveAll()`, `LoadAll()`, `Snapshot()`.

Shared: `Get( id )`, `GetAll()`, `FindAt( cx, cy )`, `GetAtPos( pos )`, `FindOverlapping( cx1, cy1, cx2, cy2 )`, `Contains( lot, cx, cy )`, `FloorZ( lot, f )`, `Bounds( lot )`, `Center( lot )`, `IsOwner( ply, lot )`, `CanEdit( ply, lot )`.

### Lot hooks

| Hook | Realm | When |
|---|---|---|
| `STHC_LotCreated( lot )`, `STHC_LotRemoved( lot )` | both | a lot appears or goes |
| `STHC_LotDataUpdated( lot, moduleId )` | client | a module's section arrived |
| `STHC_LotChanged( lot )` | server | the lot's header changed (size, foundation) |
| `STHC_LotLoaded( lot )` | server | after a load: **rebuild your entities here** |
| `STHC_LotPreSave( lot )` | server | just before saving: flush any live state into `lot.data` |
| `STHC_CanCreateLot( ply, cx1, cy1, cx2, cy2 )` | server | return `false, reason` to refuse |
| `STHC_CanEditLot( ply, lot )` | shared | return a bool to override edit rights |
| `STHC_CanMoveLot( ply, lot, x, y, r )`, `STHC_LotMoved( lot, oldHeader, r )` | server | Move lot |

**Move lot and turned lots.** `STHC.LotMove.Move( ply, lotId, x, y, r, hintZ )` moves a whole lot, and placing a saved lot can turn it. Lot data is transformed by `saves/sv_lot_transform.lua`. If your module stores positions, store them as cells or edge keys (which the transform knows how to move), or hook `STHC_LotMoved` and fix your own records.

## 5. Saving and loading

### The map file

Every lot and every map-wide system saves into one JSON file per map, `data/sthc/<map>.json`. The same snapshot is used for the admin save slots (`saves/sv_saves.lua`) and the copy kept inside GMod saves (`entities/sthc_savedata.lua`).

```lua
{
  version = 3, map = "gm_flatgrass",
  lots = { { id, owner, cx, cy, w, h, z, foundation, name, data = { walls = ..., furnish = ..., ... } }, ... },
  roads = STHC.Roads.Serialize(),     -- roads, drawn sidewalks, styles
  fences = ..., forests = ..., outdoor_street = ...,   -- base map-wide sections
  urbs_rail = ..., urbs_subway = ..., urbs_bus = ...,  -- added by To The Urbs!
}
```

Older files (versions 1 and 2) still load. Autoload on map start and autosave (on shutdown, and every `sthc_autosave_interval` seconds while `STHC.Lots.Dirty`) are on by default (`sthc_autoload`, `sthc_autosave`).

### Adding a map-wide section

Anything not tied to a lot (fences, forests, street pieces, the monorail) hooks into the map save:

```lua
hook.Add( "STHC_MapSave",  "MyPack", function( out ) out.mypack = MyPack.Serialize() end )
hook.Add( "STHC_MapLoad",  "MyPack", function( t )   MyPack.Load( t.mypack or {} ) end )  -- a missing section loads as empty
hook.Add( "STHC_MapClear", "MyPack", function()      MyPack.Clear() end )
-- after any change:
STHC.Lots.Dirty = true
```

Pick a section name that starts with your pack's name. Saves from players who don't have your pack keep your section untouched only if nothing rewrites the file in between, so treat a missing or unknown section as "nothing built yet" and never error on it.

### The lot library and stock lots

Players save single lots to a per-player library on the server (Lots tab). A saved lot is a snapshot of `header`, `data`, `fences`, `paths` (sidewalks) and `meta`. A lot copied through the library gets new furniture keys, so anything you key by furniture key starts fresh.

You can bundle lots with an addon as a **stock pack**: build the houses, save them into a category, run `sthc_lotpack_export "<category name>" <packid>`, and copy the `data_static/` and `materials/` folders it writes into your addon's root. `data_static/sthc/lotpacks/<packid>/pack.txt` holds `{ name, order, desc, items = { ["1"] = { name, w, h, floors, props, thumb } } }` and each `lot_<n>.txt` is a lot snapshot. The files are `.txt` because Workshop addons always allow `.txt` in `data_static/`. See `docs/LOTS.md`.

### GMod's own save and undo

Pieces use GMod's `undo` library (`undo.Create`, `undo.AddEntity`, `undo.SetPlayer`, `undo.Finish`), and Ctrl + Z in build mode runs `gmod_undo`. For data-driven systems the packs register a custom undo function that restores the previous record, the way fences and the monorail do. The `sthc_savedata` entity carries a whole snapshot inside a GMod save, so a GMod save restores the town too.

## 6. Permissions and limits

`STHC.PlayerCanBuild( ply, lot, action )` (shared) is the one gate. It checks the player holds the tool, then runs `hook STHC_CanBuild( ply, lot, action )`, then checks lot ownership (`CanEdit`: owner or admin). **Call it on the server for every request.** `STHC.IsInBuildMode( ply )` tells you whether that player has the build interface open.

Specific systems have their own hooks: `STHC_CanPaint`, `STHC_CanPlaceRoad`, `STHC_CanPlacePath`, `STHC_CanRemoveRoad`, `STHC_CanPlaceCurve`, `STHC_CanPlaceFence`, `STHC_CanRemoveFence`, `STHC_CanBulldoze`. A prop protection addon or a gamemode can use them to plug in its own rules.

**Per-player limits** (lots, lot size, props, floors) live in `multiplayer/`. They guard actions by name before the owning module runs:

```lua
-- top level of an sv_ file
STHC.MP.Guards.mypack_place = function( ply, lim, data )
	if MyPack.CountFor( ply ) >= 20 then return "You can only place 20 of these" end
end
```

Returning a string refuses the action and shows it to the player. Guards wrap `STHC.Net.RegisterAction`, so the order modules load in doesn't matter. `STHC.MP.Limits( ply )` returns `{ lots, lotSize, props, floors }` (nil when the player has no limits) and `STHC.MP.Usage( ply )` returns `{ lots, props }`.

## 7. Networking

- Every net message name starts with `sthc_` (packs use `sthc_xp_...`). Register your own with `util.AddNetworkString` in an `sh_` or `sv_` file at load time.
- For simple "client asks, server does" requests, use the **generic action channel** instead of a new message. It handles rate limiting, the tool and build-mode check, and compressed JSON for you.

```lua
-- server
STHC.Net.RegisterAction( "mypack_place", function( ply, data )
	local lot = STHC.Lots.Get( tonumber( data.lot ) )
	if not lot or not STHC.PlayerCanBuild( ply, lot, "mypack_place" ) then return end
	-- validate EVERY field: ranges, floor 1..MaxFloors, cells inside the lot ...
end, { requireBuildMode = true, requireTool = true } )   -- both default to true

-- client
STHC.Net.SendAction( "mypack_place", { lot = lot.id, cx = 3, cy = -2, floor = 1 } )
```

- Payloads are `util.TableToJSON` plus `util.Compress`; anything over about 60 KB compressed is refused. Use string keys for sparse maps.
- `STHC.Net.Notify( ply, "Not your lot", "error" )` shows a message in the player's build UI.
- Core messages: `sthc_action`, `sthc_buildmode`, `sthc_lot_sync`, `sthc_lot_remove`, `sthc_request_sync`, `sthc_notify`.
- For entity state, the addon prefers NetworkVars on the entity, NW2 vars for small extras (`sthc_paint_<side>`, `sthc_furn_key`), and lot data for anything that must be saved. Clients ease animations themselves from a start time (lights, fans, doors), so the server sends a switch, not every frame.

## 8. Built pieces: the `sthc_base` entity

Every wall, tile, door, window, roof, foundation and road piece is a real mesh with VPhysics collision, derived from `sthc_base`:

```lua
ENT.Base = "sthc_base"
ENT.Type = "anim"
ENT.PrintName = "My piece"
function ENT:SetupPieceData()            -- extra NetworkVars (Int slot 2+, String slot 1+)
	self:NetworkVar( "Int", 2, "Length" )
end
```

- NetworkVars `LotID`, `Floor` and `PieceType`; `ENT.STHC_IsPiece = true`.
- `Initialize` sets up `SOLID_VPHYSICS`, `MOVETYPE_NONE` and frozen motion, and blocks the physgun. Only the tool and the remover may touch a piece. Override `ENT:PieceInitialize()` for extra setup, never `Initialize`.
- `ENT:SetPieceOwner( ply )` also sets the CPPI owner when a prop protection addon is installed.
- On the client a piece hides when it is above the viewed floor. Override `ENT:DrawPiece( flags )` to draw it yourself and `ENT:ShouldHideInBuild()` to change the hiding.
- `STHC.Lots.Remove` deletes every piece with that `LotID`.
- Pieces draw from compiled `.mdl` files when they exist and fall back to Lua meshes with the same shape, texture, paint and convex-hull collision when they don't. That is why walls, roofs and fences work before their models are compiled.

**Collision helpers.** `STHC.Phys.InitHulls( ent, hulls, surfaceprop, mins, maxs, noSplit )` gives a Lua-mesh entity convex collision on both realms. For long curved things (roads, tunnels, track) `STHC.SmoothCollision` turns a path into a few long convex pieces instead of hundreds of short ones (`SC.PathSections`, `SC.Strip`, `SC.Strips`); see `docs/SMOOTH_COLLISION.md`.

**Lighting and materials.** Make lit materials with `STHC.LitMaterial( name, kv, hint, ... )` instead of `CreateMaterial( name, "VertexLitGeneric", kv )`, and build meshes with `STHC.Shading.NewMesh()` and `STHC.Shading.MeshNormal( n )`, so they get the addon's Phong highlights (hints are a material key, texture path, surfaceprop or a profile such as `wood`, `metal`, `glass`, `fabric`, `matte`). Pieces drawn from parts go through `STHC.Shading.PartFacesDefight` to stop z-fighting between overlapping faces.

## 9. The build interface

### Build modes

Every tool in the build UI is a mode, registered on the client:

```lua
STHC.RegisterMode( "mypack_tool", {
	name = "My Tool", icon = "icon16/brick.png", order = 90,
	group = "build",                       -- or "furnish"
	tooltip = "Click and drag along grid lines",
	ShowGrid = true,                       -- core draws the grid and the cursor cell
	PanelWidth = 640, PanelHeight = 130,   -- options panel size

	BuildPanel      = function( self, parent ) end,   -- fill the options panel
	OnEnter         = function( self ) end,
	OnExit          = function( self ) end,
	Think           = function( self, cursor ) end,
	OnMousePressed  = function( self, code, cursor ) return true end,   -- true = handled
	OnMouseReleased = function( self, code, cursor ) end,
	OnMouseWheeled  = function( self, delta, cursor ) end,              -- true = handled, else zoom
	OnKeyPressed    = function( self, key ) end,                        -- true = handled, else core keys
	DrawPreview     = function( self, cursor ) end,   -- 3D, in PostDrawTranslucentRenderables
	HUDPaint        = function( self ) end,           -- 2D
	HasInHand       = function( self ) end,           -- Esc empties the hand while this is true
} )
```

Every callback gets the def as `self` and runs inside `pcall`, so a bug in your mode shows an error instead of breaking the interface. Registering an id that already exists replaces it. `STHC.Modes.Set( id )`, `STHC.Modes.GetActive()`, hooks `STHC_ModeChanged( new, old )` and `STHC_ModeRegistered( id, def )`.

### The cursor

`STHC.GetCursorTrace()` (cached per frame) and every callback's `cursor` are a real `TraceResult` extended with:

| Field | Meaning |
|---|---|
| `StartPos`, `Normal` | the ray (also `STHC.GetCursorRay()`) |
| `floor` | the current floor |
| `planeZ`, `planePos` | Z of the current floor plane, and where the ray hits it |
| `cx`, `cy` | the cell under `planePos` |
| `gx`, `gy` | the nearest corner |
| `fx`, `fy`, `fgx`, `fgy` | the same on the half grid |
| `lot` | the lot containing that cell, or nil |

The trace ignores the local player and pieces above the current floor. Grid tools should use `planePos`, `cx` and `gx`, like The Sims; use `Entity` to click existing pieces.

### Client state and camera

- `STHC.IsInterfaceOpen()`, hooks `STHC_BuildModeOpened` and `STHC_BuildModeClosed`.
- `STHC.Client.GetFloor()`, `SetFloor( n )`, hook `STHC_FloorChanged( new, old )`.
- `STHC.Client.WallView` is `"up"`, `"cutaway"` or `"down"`; hook `STHC_WallViewChanged`.
- `STHC.Client.ActiveLot` (the lot under the camera focus), hook `STHC_ActiveLotChanged`.
- `STHC.Camera.Focus`, `ViewOrigin`, `ViewAngles`, `SetFocus( pos )`, `Rotate( deg )`, `Zoom( notches )`.
- `STHC.Client.HasInHand()`, `EmptyHand()`, hooks `STHC_HandEmptied`, `STHC_HandSwitched`.

### Tabs, rail and skin

- **Tabs.** `cl_tabs.lua` maps modes to the tab strip. Add or change a tab with `STHC.Tabs.Define{ id, name, icon, order, group, modes = { { modeId, label }, ... } }`. Players can reorder and hide tabs, so never assume a tab's position.
- **Rail.** Tool panels use a narrow rail of icon buttons on the left and picture cards: `STHC.Rail.Create( parent )`, `rail:Add{ icon, label, active, click }`, `STHC.Rail.Cards( parent, h )`, `STHC.Rail.CategoryList`, `STHC.Rail.TileStrip`. `STHC.Rail.Icon( name )` finds `materials/st_homeconstruct/ui/tools/<name>.png`.
- **Skin.** The UI uses its own Derma skin (`sthc_mockup`), or the player's own with `sthc_ui_skin derma`. **Don't hard-code colors** in option panels. Use plain `DButton` and `DLabel` panels and the helpers: `STHC.Skin.SetActive( btn, on )`, `STHC.Skin.ToggleButton( parent, label, icon, isActive, onClick )`, `STHC.Skin.Label( lbl, dim )`, `STHC.Skin.PaintPanel / PaintSheet / PaintButton`, and the colors in `STHC.Config.UI` (refreshed each time build mode opens).
- **Other helpers.** `STHC.UI.MakeButton`, `STHC.UI.Notify( text, kind )`, `STHC.UI.RefreshOptions()`, `STHC.UI.IsCursorOverUI()`, `STHC.UI.Confirm{ title, body, ... }`, and `hook STHC_TopBarButtons( add, bar )` to put a button in the top bar.
- **3D draw helpers** for `DrawPreview`: `STHC.Grid.DrawCell`, `DrawCellRect`, `DrawLine`, `DrawEdge` (a ghost wall).
- **The eraser.** `STHC.Erasing()` is true while the Remove tool is on. `STHC.Erase.Adapters[ modeId ] = { field, value }` lets your mode be a remove tool too.

### Settings pages and keybinds

```lua
-- a page in the Settings window
STHC.Settings.RegisterSection{ id = "mypack", name = "My Pack", icon = "icon16/star.png", order = 80,
	build = function( page, ctx ) local W = STHC.Settings.W --[[ W.Row, W.Switch, W.Slider ... ]] end }

-- or, under the EXPANSIONS heading, shown only when your pack says it is available
STHC.Settings.RegisterExpansion{ id = "mypack", name = "My Pack", pack = "My Pack", icon = "icon16/star.png",
	available = function() return true end, build = function( page, ctx ) end }

-- a key players can rebind in Settings > Keybinds
STHC.Keys.Register( "mypack_rotate", { name = "Rotate my thing", group = "Hand",
	keys = { { KEY_R } }, scope = "hand", tool = "mypack_tool" } )
-- in OnKeyPressed: if STHC.Keys.Is( "mypack_rotate", key ) then ... return true end
```

## 10. The systems, one by one

Each system below lists what it stores and the parts of its API other code is meant to use. The full detail is in the matching file in the addon's `docs/` folder.

### Lots, foundations and floors

**Folder** `floors/` · **Data** `lot.data.floors` · **Modes** `foundation` (Lot), `floor` (Floor tiles)

Lots are drawn from 4x4 to 64x64 cells and resized by their edges. The foundation is optional (8 to 96 units) and raising it moves everything on the lot. Floor tiles merge into as few pieces as possible (a 16x16 floor is one prop), split into triangles along diagonal walls, and can overhang the floor below by two cells. Painting floors goes by cell (`STHC.Floors.PaintRect`), independent of the entity under the cursor. Hooks `STHC_FloorsChanged`, `STHC_FloorsRebuilt`. The basement is floor index 0. Upper floors hide while you look at a lower one through `STHC.Floors.LevelVisibility` (`floors/cl_visibility.lua`).

### Walls, doors and windows

**Folder** `walls/` · **Data** `lot.data.walls = { v = 1, f = { f1 = { [edgeKey] = rec } } }` · **Modes** `walls`, `openings`, `windows`

One record per one-cell grid edge (or diagonal). `rec` holds paint per face (`a` is the model's +Y face, `b` the -Y face) and an opening (`o` kind on the first cell, `c = 1` on the other cells of wide ones, `h = 1` for a flipped hinge, `v` for a low or high window). `STHC.Walls.ComputePieces( edges )` is pure and shared: it merges straight runs into `wall_1x` to `wall_16x`, splits them at openings and paint changes, closes corners and flood-fills rooms (indoors gets `paint_white`, outdoors `siding_white`). `SyncFloor` diffs pieces by signature, so untouched walls stay put.

Server API: `STHC.Walls.SetEdges( lot, floor, { { gx, gy, dir }, ... }, add )`, `SetOpening( lot, floor, gx, gy, dir, kind, flip, changes, variant )`, `RemoveOpening`, `PaintEdges( lot, floor, keys, "a"|"b", path )`, `QueueSync( lot, floor )` after editing the data yourself, `SyncLot( lot )`. Hook `STHC_WallsChanged( lot, floor )`. Also: half walls (a set height per edge), pillars, corner caps, split paint, Move walls, and window decorations (`walls/sh_window_decor.lua`). See `docs/WALLS.md`.

### Roofs and ceilings

**Folder** `roofs/`, `ceilings/` · **Data** `lot.data.roofs = { v = 1, n, f = { f1 = { r3 = rec } } }`

```lua
rec = { x, y, w, h,                 -- covered cells
        t = "gable"|"hip"|"flat"|"halfgable"|"halfhip",
        p = 1..4,                   -- pitch
        rh = units | nil,           -- set ridge height (nil = from the pitch)
        d = "x"|"y" | "+x"|"-x"|"+y"|"-y",   -- ridge direction, or the flat edge of a half roof
        m, u, g, gi }               -- materials: top, underside, gable outside, gable inside
```

`STHC.Roofs.ComputePieces( rec, key, ctx )` is pure and shared. Touching roofs join (valleys, hips meeting gables), each sloped face is one piece from eave to ridge cut into 16/8/4/2/1-cell lengths, and gable end walls are always Lua meshes because their outline depends on the roofs around them. Server: `STHC.Roofs.Add( lot, floor, rec ) -> key`, `Remove( lot, floor, key )`, `QueueSync`, `SyncLot`; actions `roofs_place`, `roofs_restyle`, `roofs_move`, `roofs_remove`; hook `STHC_RoofsChanged( lot, floor )`. Walls can run up to the roof (vaulted rooms), roofs can be cut out with Adjust roof, and ceilings are painted from below (hook `STHC_CeilingsChanged`). See `docs/ROOFS.md`.

### Stairs and elevators

**Stairs** (`stairs/`): `lot.data.stairs = { v = 2, s = { ["f|cx:cy"] = { f, x, y, d, st, mt, mf, ms } } }`, with `x, y` the bottom cell, `d` the climbing direction (0 +X, 1 +Y, 2 -X, 3 -Y) and `st` the style. Stairs cut their own stairwell in the floor above. Hook `STHC_StairsChanged`.

**Elevators** (`elevators/`): `lot.data.elevators = { v = 1, e = { ["x:y"] = { x, y, d, f1, f2, st } } }`, a 2x2 shaft from stop `f1` to `f2` with doors on side `d`. Everything is drawn from Lua meshes. Riders are held on a standing seat parented to the car, which the monorail, subway and buses reuse. Hook `STHC_ElevatorsChanged`.

### Basements and pools

**Folders** `basement/`, `pools/` · **Data** `lot.data.basement`, `lot.data.pools`

The map's ground can't really be dug, so basements and pools are drawn through a stencil hole in the ground. A basement is one walkable room per lot on floor 0 (B1), with its own movement code underground (only the basement's walls, floors and pieces are solid) and stand-ins for players down there. Pools keep lot-relative cells. To The Urbs! reuses the same tricks for the subway. Hook `STHC_BasementChanged`. See `docs/BASEMENTS.md`.

### Paint and textures

**Folder** `paint/` · **Data** `lot.data.paint` for unmanaged pieces; managed pieces keep paint in their own data

The paint brush works on anything that declares itself paintable:

```lua
ENT.STHC_PaintType  = "wall" | "floor" | "road" | "roof"
ENT.STHC_PaintSlots = { interior = 0, exterior = 1 }   -- walls: submaterial per side
                    -- { top = 0, bottom = 1 }          -- floors, roads, roofs
```

- Optional methods: `ENT:STHC_GetPaintSide( hitPos, hitNormal )`, `STHC_GetExteriorDir()`, `STHC_GetEndpoints()` / `STHC_GetEdges()` (for room fill), `STHC_GetCells()`, `STHC_GetLevel()`.
- **Managed pieces** set `ENT.STHC_PaintManaged = true` and implement `ENT:STHC_ApplyPaint( side, path, hitPos, id, ply )`. The paint module then only calls that; the piece saves the paint, sets NW2 `sthc_paint_<side>` and adds its own undo. Walls, roofs and roads work this way.
- For unmanaged pieces the module sets the submaterial, the NW2 id, a duplicator modifier and `lot.data.paint`, and re-applies it when pieces respawn.
- **More textures:** `STHC.Paint.RegisterMaterial{ id, name, category = "wall"|"floor"|"road"|"roof", path }`, then `STHC.Paint.BuildSwatches()` to group color versions of one texture onto one card (fields `swatch`, `swatchName`, `variant`, `swatchDefault`). Textures from Steventechno's House Pack 3 and Buildings Pack 2.0 are registered with `pack` and `group` fields and hide when the pack isn't mounted.
- A texture strip for any mode: `STHC.OpenTexturePicker( parent, category, onPick )`. Opt a mode into the Draw / Paint switch with `STHC.Paint.AddPaintTool( modeId, category )`.
- Hooks: `STHC_CanPaint( ply, ent, side, id )` (return false to deny), `STHC_PaintApplied( ply, ent, side, id )`.

Textures are 512x512 DXT1 and tile once per 64-unit cell. See `docs/PAINT_CONTRACT.md`.

### Fences and gates

**Folder** `fences/` · **Data** map-wide, `STHC.Fences.Edges[ edgeKey ] = { s, z, g, gi, o, l, f }`, saved as the `fences` section

Fences are drawn anywhere on the map, not just on lots, on grid edges and diagonals. Gates are 1 to 6 cells wide. Limits in `STHC.Fences.Config` (128 cells per drag, 2048 per player, 12000 total). Hooks `STHC_CanPlaceFence( ply, gx, gy, dir, style )`, `STHC_CanRemoveFence( ply, key, rec )`, `STHC_FencesChanged()`. Fences are the reference example of a map-wide system that saves through `STHC_MapSave`.

### Roads, sidewalks and driveways

**Folder** `roads/` · **Data** map-wide, `STHC.Roads.Serialize()` (version 4)

Roads are laid on a coarser road grid of tiles. Corners, T junctions and crossroads form by themselves; curves, driveways, styles (asphalt, city, cobblestone, dirt and more) and roads without sidewalks are all part of the same tile set. Pieces are merged into few props and use smooth collision so vehicles don't bump on seams.

```lua
STHC.Roads.Tiles                           -- [ "i:j" ] = { i, j, z, axis }
STHC.Roads.HasTile( i, j ), STHC.Roads.IsCellRoad( cx, cy )
STHC.Roads.IsAreaBlocked( x0, y0, x1, y1 ) -- does a world rect overlap a road?
STHC.Roads.TileBounds( i, j )
STHC.Roads.Paths                           -- drawn sidewalk cells [ "cx:cy" ] = { x, y, z }
STHC.Roads.HasPath( cx, cy ), STHC.Roads.PathCellBlocked( cx, cy )
STHC.RoadLayout.WorldToTile( x, y ), STHC.RoadLayout.TileCenter( i, j )
-- server
STHC.Roads.Serialize(), STHC.Roads.Load( t ), STHC.Roads.Clear()
```

Hooks: `STHC_CanPlaceRoad( ply, i, j, z )`, `STHC_CanPlacePath( ply, cx, cy, z )`, `STHC_CanRemoveRoad( ply, tile )`, `STHC_RoadsChanged()` (both realms), `STHC_RoadStyleChanged`. Road styles are registered in `roads/sh_road_styles.lua`, which is how To The Urbs! adds its four-lane avenues.

**Decent Vehicle.** With the Decent Vehicle addon installed, `decentvehicle/` lays waypoints along every road lane. After each rebuild `STHC.DVBridge.Junctions[ "i:j" ][ side ]` is the waypoint where cars enter that tile from each side (N 1, E 2, S 4, W 8) and `hook STHC_DV_Built( STHC.DVBridge )` fires, so a traffic light addon can hold cars at a junction.

### Furnish: the catalog and the hand

**Folder** `furnish/` · **Data** `lot.data.furnish = { n, items = { [key] = rec } }` · **Actions** `furnish_place`, `furnish_move`, `furnish_remove`

```lua
rec = { m = model,               -- a .mdl path, or a built-in id like "sthc:living_sofa3"
        x, y, yaw, f,            -- world X / Y, degrees, floor
        z, on,                   -- small items on a top: height above the floor, key of the piece below
        s,                       -- skin / style index (only when not 0)
        fo,                      -- chair front offset
        lit }                    -- lights that are on
```

Placed models are frozen `prop_physics` that only the tool can touch. The catalog (`F.BuildCatalog`) is built from four places:

1. `F.Items`: hand-picked entries `{ model, name, cat }`, the stock HL2 furniture.
2. Every model inside the mounted Workshop packs listed in `F.WorkshopPacks` (and any addon with "furniture" in its title).
3. `F.ScanFolders`: model folders scanned four levels deep.
4. Auto-detect: any top-level `models/<folder>/` whose name contains `furniture`, `steventechno` or `furnish`.

Then `hook STHC_FurnishCatalogBuilt( cat )` runs, so you can edit entries (`e.tab`, `e.cat`, `e.name`) before they are filed. Items are filed by **source** (`F.Sources`: Half-Life 2, Steventechno's Furniture, Steventechno's Electronics, Towns & Cities, other addons; each with Workshop ids, title words and model folders) and by **room** (`F.Categories`, guessed from words in the model path). Everything in the Furnish group shows under **Home Furnishings**, except entries with a `tab` (Public Furnishings, Games n' Fun, To The Urbs!).

The tables you can extend without touching the code:

| Table | Effect |
|---|---|
| `F.Names[ fileName or path ] = "Nice name"` | catalog name |
| `F.SeatModels[ model ] = true / false` | force a model to be a chair, or not |
| `F.SeatHeights[ model ] = units` | seat height above the chair's bottom |
| `F.TableModels[ model ] = "desk" / "dining" / false` | where chairs snap |
| `F.SurfaceItemModels[ model ] = true / false` | can stand on tables and shelves |
| `F.Exclude` | words that hide a model (keep it short) |

Players fix a model whose front is wrong with F in the hand; that is stored per client in `data/sthc/furnish_fronts.json`. The server only spawns models in its own catalog, so servers need the same content mounted (`resource.AddWorkshop`). Hook `STHC_FurnishChanged( lot )` runs after every change. See `docs/FURNISH.md`.

#### Built-in pieces (`F.Builtins`)

Pieces the addon draws itself (kitchen, bathroom, lights, living room, outdoor, clubs, chairs, plants) use the same records and the same hand, with a special model id and a definition in `F.Builtins[ model ]`. The base sets these fields for its own pieces:

| Field | Realm | Meaning |
|---|---|---|
| `model`, `name`, `icon`, `tip`, `order` | shared | catalog entry |
| `cat`, `tab`, `homeCat` | shared | room, tab (`"cities"`, `"gamesnfun"`, `"urbs"`), Home Furnishings room override |
| `class`, `kind` | shared | the entity class it spawns, and its index in its item list |
| `Styles` | shared | swatch card colors and names |
| `Snap( x, y )`, `SnapYaw( yaw )`, `yawStep` | shared | placement grid |
| `CanPlace( lot, floor, x, y, yaw, ignoreKey )` | shared | ok, why not, key to replace |
| `Bounds()`, `Mask(...)` | shared | footprint and joining (counters) |
| `surface`, `top`, `seat`, `wallMount` | shared | goes on tops, takes things on top, is a chair, hangs on walls |
| `DrawGhost( origin, yaw, mask, col, alpha )`, `FixYaw( x, y )` | client | the ghost in the hand |
| `Spawn( lot, key, rec ) -> ent` | server | create the entity from a record |
| `Check( lot, rec, ignoreKey ) -> ok, why, replaceKey` | server | tidy and validate a placement |

The easiest way to make a built-in is to add an item to one of the existing families (living, outdoor) instead of writing a definition from scratch, as the next section shows.

### The addon's own furniture sets

Most drawn furniture shares one pattern: an **item list**, a **styles** table, a generated **parts** file and one entity class per family.

| Family | Item list | Entity | Model ids |
|---|---|---|---|
| Living room, bedroom, office, shops, restaurant, electronics, game tables | `STHC.Living.Items` (`LV`) | `sthc_living` | `sthc:living_<id>` |
| Outdoor and street pieces, plants and trees | `STHC.Outdoor.Items` (`O`) | `sthc_outdoor` | `sthc:outdoor_<id>` |
| Nightclub | `STHC.Clubs.Items` | `sthc_club` | `sthc:club_<id>` |
| Kitchen | `STHC.Kitchen` | `sthc_counter` | `sthc:counter` ... |
| Bathroom | `STHC.Bathroom` | `sthc_bath` | |
| Lights, fans, switches | `STHC.Lighting` | `sthc_light` | `sthc:light_ceiling` ... |
| Office chairs | `STHC.Seating` | `sthc_chair` | |

A living item looks like this (from `living/sh_living.lua`):

```lua
{ id = "sofa3", cat = "living", name = "Three-seat sofa", order = 301, styles = "sofa",
  wall = true, yawStep = 90, arrowLen = 34, fp = { 3, 1 },         -- footprint in 32-unit squares
  seats = { { x = 3, y = -27.3, z = 18, back = 30 }, ... },        -- E sits, one person per seat
  hulls = { { -16, -47, 0, 16, 47, 18 }, ... },                    -- collision boxes
  tip = "Three-seat sofa with loose cushions. ..." }
```

Other flags: `light = { pos, size, bright, glow }` (E turns it on and it casts light), `table = "desk" | "dining"` (chairs snap), `top` (small items go on it), `surface` (it goes on tops), `hang` (hangs on a wall), `chair`, `snap`, `tab`, `ownMenu`, `noBatch`. Shapes live in `LV.PartsData[ id ]` and colors in `LV.Styles[ styles ]`, where a style maps part roles (`main`, `accent`, `frame` ...) to colors and can swap materials.

**Kinds are positions in the list and are saved.** Always **append** to the end of `LV.Items` or `O.Items`, never insert or reorder, or every saved piece after that point turns into a different piece. Register your appended items at the top level of an `sh_` file in a folder that sorts after `living/` (for example `xp_mypack/`): `LV.RegisterBuiltins()` runs in `STHC_ModulesLoaded` and turns every item into a Furnish entry.

The shapes are generated, not hand-written: `tools/gen_living.py`, `gen_outdoor.py`, `gen_clubs.py` and friends write the parts files and render the catalog icons (`materials/st_homeconstruct/ui/tools/<family>_<id>.png`). The packs ship their own generator that imports the base's helpers (`gen_games_furniture.py`, `gen_urbs_props.py`).

Wrapping works too: the Games n' Fun tables are ordinary living pieces, and the pack wraps `LV.DrawEnt` (to draw the board and pieces on top) and `LV.Use` (to start the game), keeping the base function in `LV.XP_BaseDrawEnt`.

**Public Furnishings** (mode id `cities`) shows every catalog entry with `tab = "cities"` by category. Add a category with `STHC.Cities.AddCategory{ id, name, icon, order }` (Clubs is 10), then give entries `tab = "cities", cat = "<id>"`.

**Street pieces off lots.** Outdoor items with `street = true` can also go on sidewalks and open ground, saved map-wide in the `outdoor_street` section (128 per player, 4000 in all). A piece can snap itself to a spot with `def.StreetSnap( def, x, y )` or `O.StreetSnappers[ model ] = function( def, x, y ) return x, y, yaw end`; that is how traffic lights jump to junction corners and bus stops to the grass strip. Other piece sets can join the outdoor family with `O.RegisterBuiltin( kind )`, `O.SetupDefServer( def )`, `O.SetupDefClient( def )` and the per-item hooks `it.Bounds`, `it.GetMeshes( style )`, `it.DrawGhost( pos, yaw, col, alpha )`.

### Wall objects

**Folder** `wallobjects/` · **Data** `lot.data.wallobjects = { n, items = { [key] = { m, x, y, dz, yaw, f } } }`

Posters, paintings, mirrors, clocks, signs, curtains, flags and LED strips. `dz` is the height above the floor plane, so they follow foundation changes. Actions `wallobj_place`, `wallobj_move`, `wallobj_remove`. Helpers `STHC.WallObjects.SnapHeight( heights, startIndex, dz )` and `WallFace( hitPos, hitNormal )`.

An expansion can add a whole **kind** of addon-drawn wall object with `STHC.WallObjects.RegisterKind( prefix, kind )`. Catalog keys are `"<prefix>:<id>"` and `rec.m` is that key. The server spawns `kind.class` and calls `kind.Setup( ent, rec )`; `kind.Read( rec, data, old )` validates the kind's own fields. On the client the hand draws the ghost with `kind.Draw`, sends `kind.Send`'s fields, lifts with `kind.FromEnt`, and passes Shift + wheel to `kind.Wheel` (and the size key to `kind.WheelSize`). Records of a kind whose pack isn't installed are kept, but nothing spawns. Pictures & Community is built entirely on this.

### Plants, trees and forests

**Folder** `plants/` · **Data** plants are outdoor pieces; forests are map-wide (`forests` section) · **Actions** `forest_build`, `forest_cut`

32 plants are generated from recipes in `plants/sh_plants_gen.lua`, plain Lua with a seeded random generator, so every client builds exactly the same tree and the Python tools run the same file through LuaJIT for icons and billboards. Trunks are real geometry; leaves are alpha-tested cards. Far trees become billboards (`sthc_lod_trees`).

A **forest** is one record and one `sthc_forest` entity: only the box, seed, density and tree list go over the network, and the server and every client work the trees out the same way. The spec travels in four 500-character network strings because the engine cuts one at 511. Forests draw from one `PostDrawOpaqueRenderables` hook in 1024-unit regions. Lots, roads and sidewalks always stay clear. Limits in `P.ForestConfig`.

To add a plant: write a recipe in `sh_plants_gen.lua`, add it to `P.Items` and its colors to `P.Styles`, run `python3 tools/gen_plants.py`. If you add plants from another folder, call `P.Register()` (safe to run more than once) after `O.Items` exists.

### Object menus (E on anything)

**Folder** `radial/` · **Net** `sthc_interact_open`, `sthc_interact_do`

Pressing E on a usable object opens a Sims-style radial menu; Shift + E runs the object's own `ENT:Use`. With Quick use on (the default), an object with exactly one option acts at once. New usable objects should register here rather than act straight from `ENT:Use`:

```lua
-- shared file
STHC.Interact.Register( "mypack_vending", {
	title = "Vending Machine",                       -- or function( ent ) -> string
	options = function( ent, ply, state )            -- runs on both realms
		return {
			{ id = "buy", arg = "cola", label = "Buy Cola", icon = "icon16/cup.png" },
			{ id = "use", label = ent:GetOn() and "Turn Off" or "Turn On" },  -- "use" calls ENT:Use
			{ label = "Help", run = function( ent ) chat.AddText( "..." ) end }, -- client only
		}
	end,
	actions = {                                      -- server
		buy = function( ent, ply, arg ) ... end,
	},
} )
```

- Def fields: `filter( ent, ply )` (false means no menu), `state( ent, ply ) -> string` (server-only facts sent with the menu), `open( ent, state )` (draw your own menu), `quick = false`, `shiftMenu( ent, ply )` (a second menu on Shift + E).
- Option fields: `id` / `arg` or `run`, `label`, `icon`, `active`, `disabled`, `submenu`, `order` (default 50).
- The server checks reach (200 units) before running an action.
- **Add options to someone else's class** with `STHC.Interact.AddOptions( class, key, { options, actions } )`. Start your action ids with your pack's name so they can't clash.
- Other calls: `STHC.Interact.Open( ent )`, `OpenFor( ply, ent, state )`, `Send( ent, id, arg )`, `RawUse( ent, ply )`, `Has( ent, ply )`; a free-standing menu with `STHC.Radial.Open{ title, options }`.

See `docs/OBJECT_MENUS.md`; `radial/sh_interact_base.lua` registers every base object and is a good place to copy from.

### Lighting

**Folder** `lighting/` · **Data** Furnish records with ids like `sthc:light_ceiling`, `sthc:fan`, `sthc:switch`, plus `lit = true` while on

Ceiling lights, pendants, fans, sconces and switches. The entity networks only the switch (`On`, the time it flipped `T0`, and where the light and fan were at that moment); clients ease the fade and spin themselves. A light switch works every light in its room, and Shift + E on it sets color and intensity. Rooms have their own interior light (`lighting/cl_interior.lua`) and point lights fill them like GMod's light entity. Lamps, fireplaces and candles in the living family use `LV.HasLight`. With Wiremod installed, `wire_support/` gives lights, fans, switches, garage buttons and streetlamps `On` / `Toggle` inputs and `On` / `Brightness` / `FanSpeed` outputs. See `docs/LIGHTING.md` and `docs/WIRE.md`.

### TVs and electronics

**Files** `living/sh_zz_electronics.lua`, `sv_zz_electronics.lua`, `cl_zz_electronics.lua`

The Towns & Cities TVs (24" to 225", each size its own model id `sthc:living_tv_<n>`) play channels, and with Steventechno's Electronics Pack installed they play its animated screens. Hooks for other modules:

- `LV.AddTVOption{ id, label, icon, order, visible = function( ent, ply ), run = function( ent ) }` (client) adds an option to the TV's own radial (Turn On / Off is order 10, Change Channel 20, Play games 30).
- `hook STHC_TVDraw( ent, screen, level )` (client): return true to draw the screen yourself. `screen` is `LV.TVScreen( kind )`.
- `LV.ScreenOverlayChecks[ name ] = function( ent ) return drawing end`: while you draw over a screen, the set's own baked picture is left out.
- New channels: add a row to `LV.TVChannels` with an id, name, group, texture path and frame rate. MP4 video packs are prepared but switched off in the base (`LV.TVVideoPacks = false`).

### Games on the TV

**Folder** `games/` · **Net** `sthc_games_start`, `sthc_games_stop`, `sthc_games_state`, `sthc_games_view`

A game console beside a T&C TV and a controller in front of it make a games machine. One player plays; everyone nearby watches on the TV. The player's client runs the game and sends a compact **view** table about 15 times a second (at most 6 KB, relayed to players within 2,200 units), which every watcher draws.

```lua
-- client
STHC.Games.Register{
	id = "mypack_snake", name = "Snake", order = 50, blurb = "Eat, grow, don't bite yourself.",
	icon = "st_homeconstruct/games/icons/mypack_snake.png",   -- optional 10:7 picture in a 512x512 PNG
	New = function()
		local g = { score = 0, over = false }
		function g:Update( dt, In )     -- 60 times a second; In.held / In.pressed: up down left right a b start
		end
		function g:View() return { s = self.score } end   -- plain table, everything needed to draw
		return g
	end,
	Draw = function( view, W, H, t ) end,   -- draw from the view only; H is 360, W 640 (480 on the CRT)
	Card = function( x, y, w, h, t ) end,   -- menu picture when there is no icon
}
```

Drawing helpers are in `G.D`, sounds go through `G.Sfx( game, key )` with keys in `G.Sounds`, and `G.InputKind()` / `G.KeyLabel( button )` give the right button hints for keyboard or gamepad. Pairing helpers: `G.ConsoleFor( tv )`, `G.TVFor( console )`, `G.SetupFor( pad )`, `G.PadFor( tv )`, `G.PadLookedAt( ply )`, `G.ConsoleFits( tv, console )`. NW2Entity `sthc_game_console` and `sthc_game_player` sit on the TV, `sthc_game_tv` on the player. The base handles pause, holding Esc to leave, parking a game on the TV (`G.Parked`) and keeping presses between frames (`In.pend`). See `docs/GAMES.md`.

### ST-OS: working computers

**Folder** `stos/` · **Data** one filesystem per monitor in `data/sthc/stos/<map>/lot<lotId>_<furnitureKey>.json`

Any living item whose id contains `_mon_` is a computer. Sit at it and ST-OS takes the mouse and keyboard: a Linux-like desktop with Files, a Text Editor, Paint, the Sasha music player, a Terminal running a POSIX-style shell (stsh), a Task Manager and System Settings. Each change is applied on the client and sent to the server as an op (`sh_stos_vfs.lua`, `VFS.Apply`); the server runs the same code and checks storage limits and permission bits. Big files load on demand in 32 KB pieces. Players can save whole machines, and computers whose monitor disappears become "orphans" that can be recovered.

```lua
STOS.RegisterApp( "myapp", {
	name = "My App", icon = "app-about", desc = "One line", order = 50,
	w = 640, h = 420,
	Open    = function( win, args ) win.state.x = 1 end,
	Paint   = function( win, x, y, w, h ) STOS.UI.Text( "Hello", "STOS_UI", x + 10, y + 10, STOS.UI.Theme.text ) end,
	OnKey   = function( win, key ) end,
	OnChar  = function( win, ch ) end,
	Pause   = function( win, on ) end,         -- a tap of Esc (nil toggles)
	OnClose = function( win ) end,
	Preview = function( win ) return { "what watchers see" } end,
} )
```

- Files: `STOS.FS.Read / List / Write / Mkdir / Delete / Move / Copy / Chmod`. `FS.Read` returns nil for a big file that isn't loaded yet: check `FS.IsLazy( path )` and use `FS.Fetch( path, cb )` or `FS.Need( paths, cb )`.
- Shell: `STOS.Launch`, `STOS.Notify`, `STOS.ContextMenu`, `STOS.Prompt`, `STOS.Confirm`, `STOS.FileDialog`, `STOS.OpenPath` (listed at the top of `cl_stos_2_shell.lua`).
- Terminal commands go in `STOS.Commands`; a command returns its exit status (0 = success).
- Games: give the app `game = true` (and `hidden = true` to keep it out of the launcher). It opens maximized and `STOS.GameContent()` gives a 16:9 rectangle on one monitor.
- Desktop skins: `STOS.Skins[ id ] = { name, desc, order, DrawFrame, TitleButtons, Content, DrawPanel, LauncherRect, DrawLauncher, DrawRemote, Preview }`; anything left out falls back to ST-DE.
- Saved computers and orphans: `STOS.Saves.*` and `STOS.Orphans.*`, hooks `STHC_STOS_SavesChanged`, `STHC_STOS_OrphansChanged`.

See `docs/STOS.md`.

### Distance detail and performance

`lod/` is client only: far lots hide their small objects and lamps, far houses draw as one batched proxy mesh, objects in other rooms can hide, and trees billboard. A living item with `noBatch = true` is never merged into a house batch (use it when you draw something on top of a piece). For diagnostics, `sthc_diag` counts entities and finds duplicates and orphans, `sthc_diag_fix` repairs them, and `sthc_perf` times hooks and entities. See `docs/LOD.md`.

### Infinite Map

`infmap/` supports Meetric1's Infinite Map. On the client every position is relative to the player's chunk (`STHC.Inf.OX / OY`). Data stays in world coordinates; convert with `STHC.Inf.ToWorld( p )` and `ToFrame( p )`. Draw raw meshes in world coordinates inside `STHC.Inf.InWorld( fn, ... )`, use `STHC.Inf.GetRenderOverride / SetRenderOverride` instead of `ent.RenderOverride`, draw entities in other chunks with `STHC.Inf.DrawEnt( ent, fn, ... )`, and rebuild anything cached in frame coordinates on `hook STHC_InfFrameChanged( dx, dy )`. `STHC.Inf.TraceXY( x, y )` tells you where to trace for the ground. See `docs/INFMAP.md`.

## 11. How expansion packs work

An expansion pack is a separate addon that needs the base. It never edits base files. Instead it:

1. **Adds folders** under `lua/st_homeconstruct/` whose names sort after the base's (the `xp_` prefix). The base loader loads them like any module.
2. **Hooks into the base's tables**: appends items to `LV.Items`, registers games with `G.Register`, apps with `STOS.RegisterApp`, menus with `STHC.Interact.Register` / `AddOptions`, wall object kinds, road styles, map save sections and Settings pages.
3. **Wraps base functions** when it must change behavior, keeping the original on the table so others can still reach it (`G.XP_BaseStart`, `LV.XP_BaseDrawEnt`, `G.Menu.XP_BaseCards`).
4. **Checks before it acts** (`if not STHC or not STHC.Games then return end`) and switches its own fallbacks off when the base already does the job. For example, the Games n' Fun input latch turns itself off when the base keeps presses itself (`In.pend`), so the two never stack.
5. **Has its own tab and color.** Games n' Fun is red, To The Urbs! is orange: while the pack's tab is open the build panel's amber turns to the pack's color, and it goes back on leaving. The pack changes the colors in place in the base palettes (`STHC.Skin.Pal`, `STHC.Rail.Colors`, `STHC.UI.StyleColors`, `STHC.Config.UI`) and restores them.

A pack's `addon.json` looks like this (the `ignore` list keeps docs, sources and generators out of the Workshop upload):

```json
{
	"title"       : "Steventechno's Towns & Cities: To The Urbs!",
	"description" : "Expansion pack for Steventechno's Towns & Cities. Needs the base addon.",
	"type"        : "tool",
	"tags"        : [ "build", "fun" ],
	"ignore"      : [ "*.md", "*.psd", "*.py", "tools/*", "previews/*" ]
}
```

### Games n' Fun Pack (`STHC.GamesXP`)

Folder `xp_games/`. Adds a red **Games n' Fun** tab to Furnish, 2 to 4-player console games, game tables, arcade cabinets, pinball, slot machines, floor games and a library of PC games with the **Scream** launcher.

- **Tab and categories.** Catalog entries with `tab = "gamesnfun"` and a `cat` show in the tab. `XP.AddFunCategory{ id, name, icon, order }` adds a category, and `XP.FunAlso[ itemId ] = category` shows a base piece there too. The tab is a mode plus `STHC.Tabs.Define{ id = "gamesnfun", group = "furnish", order = 7, lead = true, ... }`.
- **More players on one TV.** The server wraps `G.StartSession` (original in `G.XP_BaseStart`). A second player who presses E at another controller joins as player 2 (`XP.Join( ply, tv, pad )`, `XP.EndGuest( tv, reason )`). In player 1's game, `XP.TakeP2()` once per Update gives player 2's `{ held, pressed }`, or nil when the CPU should play. Register a 2-player game with `G.Register{ ..., players = 2 }`. NW2Entity `sthc_xp_p2` (and `p3`, `p4`) on the TV; net `sthc_xp_guest`, `sthc_xp_leave`, `sthc_xp_in`; buttons are packed 7 bits with `XP.Pack` / `XP.Unpack`.
- **Rules screens.** `XP.Setup{ rows }` with `:Input( pressed )`, `:Cfg()` and `:View()`, drawn with `XP.DrawSetup( view, W, H, title, colour, foot )`.
- **Game tables** are living items appended to `LV.Items` with `tab = "gamesnfun"`. Rules live in plain Lua (`XP.Rules.checkers / hockey / pool / darts`) so they can be tested outside the game.
- **Arcade machines** are their own TV and console: the base's console session runs on the cabinet. Any `xp_` game a machine plays is kept off the console menu (`XP.CabinetOnly( id )`), so a new cabinet game needs no other change. A machine sets `ownMenu = true` so it gets normal radial options instead of the TV menu.
- **PC games.** A PC game is an ST-OS app with `game = true` and `hidden = true` that joins Scream's library with `XP.PC.RegisterGame{ id, app, name, genre, players, tagline, desc, controls, Art, online, Servers, Join }`. The kit `XP.PC.K` draws on a fixed 640 x 360 canvas, `K.BeginWide( x, y, w, h, 360 )` widens it for ultrawide screens and `K.Fixed( 640, fn, ... )` keeps menus centered. Field of view: `PC.Fov`, `PC.SetFov`, `PC.WideFov`, `PC.FovRow`.
- **ST-Net online games** (Brass Rain, Cranker Stank, Tinker Yard, Buttcraft, Hallow) share one pattern: a player at a PC hosts, the game is listed on every other PC, the player's own PC moves them and sends where they are 30 times a second, and the server checks each step, does the shooting and sends the game state 20 times a second as compressed JSON. Each game has `_cmd`, `_in`, `_list`, `_st` and `_joined` messages (for example `sthc_xp_cs_cmd`).
- **3D on the GPU.** Spark Kart GP, Cranker Stank and Buttcraft build their world into meshes once and draw into a render target that goes on the screen, with a software fallback (`sthc_xp_kart_gpu 0`, `sthc_xp_cs_gpu 0`).

### To The Urbs! (`STHC.UrbsXP`)

Folders `xp_urbs/` and `xp_urbs_towers/`. Adds an orange **To The Urbs!** tab to Furnish (skyscrapers, transit, traffic, fake elevators, parks, bikes, graffiti) and to Build (**Monorail**, **Subway**, **Buses**, **Skyscraper roofs**), plus four-lane roads.

- **Tabs.** Catalog entries with `tab = "urbs"` and a `cat`; categories with `UX.AddCategory{ id, name, icon, order }` (other folders can queue them early in `UX.PendingCategories`). A Build tool joins the pack's Build tab with `UX.AddBuildMode( modeId, label, order )` (client).
- **Monorail.** Track on a 256-unit (4-cell) grid, straight runs joined by curves, no switches, so every stretch is a line or a loop. `UX.Rail`, `UX.RailNodes`, `UX.RailComponents`, `UX.RailPath`. Saved as the `urbs_rail` map section; hook `STHC_UrbsRailChanged`.
- **Subway.** Built two floors under the street with the basements' stencil tricks. Stations, tunnel and Bezier curves on the same 4-cell grid, which starts wherever the first piece is built and is saved with the map. Each station comes with its own 8x8 lot. `UX.Subway`, `UX.SubNodes`, `UX.SubComponents`, `UX.SubPath`, `UX.SubCurveFor`, `UX.SubLocate( pos )` (is a position in the subway?), `UX.SubStationRects`; server `UX.SubRebuild()`, `UX.SubEnts`. Saved as `urbs_subway`; hook `STHC_UrbsSubwayChanged`.
- **Trains and riders.** The monorail car, subway car and bus share the riding code: any car with `car.STHC_Dims` and `car.STHC_SeatList` works with `UX.RailBoard` and `UX.RailSit`. A car type changes its numbers by overriding `ENT:Cfg()`.
- **Buses.** Bus stops are street pieces; routes are worked out from the road graph. `UX.BusNetwork()`, `UX.BusStopFromPos( net, x, y )`, `UX.BusRoutes( net, stops )`, `UX.BusPose( path, s )`; server `UX.BusRebuild()`. Saved as `urbs_bus` (stops save as street pieces).
- **Traffic lights** snap to junctions with `UX.JunctionSnap` and bus stops with `UX.BusStopSnap`, both registered in `O.StreetSnappers`. `UX.SignalOf( ent )` returns `"car"`, `"ped"` or nil.
- **Skyscraper roofs** are lot data (`lot.data.xp_urbs_roofs`), so they save, undo and bulldoze with the house.
- **Geometry.** `UX.SpecGeometry( spec, style )` gives the parts behind every built piece; `UX.LightOverride` sets a fixed light for places the map's light doesn't reach (underground).
- **Entities:** `sthc_xp_urb_piece`, `sthc_xp_urb_monorail`, `sthc_xp_urb_subpiece`, `sthc_xp_urb_subway`, `sthc_xp_urb_bus`, `sthc_xp_tower`.

### Pictures & Community (`STHC.XPPictures`)

Folder `xp_pictures/`. The smallest pack, and the best one to read first. It has no tab of its own: it adds a **Pictures & Community** room to Home Furnishings using a wall object kind (`sthc_pic`, entity `sthc_picture`) and catalog entries with `homeCat`. Anyone can add pictures from another addon:

```lua
STHC.XPPictures.AddSection{ id = "someone", name = "Someone" }
STHC.XPPictures.AddPicture{ id = "my_shot", section = "someone", name = "My shot",
	aspect = 16 / 9, date = "1 May 2026" }
```

Images go in `materials/st_homeconstruct/pictures/<section>/<id>.vtf/.vmt`, made by `tools/gen_pictures.py` from `tools/source/<section>/*.jpg`. A hung picture saves as `lot.data.wallobjects.items[ key ] = { m = "sthc_pic:<id>", ra = "16:9", hs = 40, ... }`.

## 12. Make your own extension

This walk-through builds a small pack, **Corner Shop**, that adds a vending machine you can place from Public Furnishings, buy from with E, and that remembers sales across saves. It touches most of the extension points in one go. Copy what you need.

### Step 1: the addon folder

```
mypack_cornershop/                        (goes in garrysmod/addons/)
├─ addon.json
├─ lua/st_homeconstruct/xp_cornershop/    loads after every base module
│   ├─ sh_xp_cornershop.lua               items, category, radial menu
│   ├─ sv_xp_cornershop.lua               actions, guards, saving
│   └─ cl_xp_cornershop.lua               drawing, settings page
└─ materials/st_homeconstruct/ui/tools/living_xp_vending.png   catalog icon
```

Use the `xp_` prefix so the folder sorts after `living/`, `outdoor/` and the rest, and give every id, net message, action and save section your own prefix (`xp_cornershop`, `sthc_xp_cs_...` is taken by Cranker Stank, so pick something unique).

### Step 2: a category and a piece

The simplest way to get a placeable, saveable, paintable piece is to append a living item. The base then handles the catalog, the hand, snapping, saving, styles and drawing from parts.

```lua
-- sh_xp_cornershop.lua
if not STHC or not STHC.Living or not STHC.Living.Items then return end
local LV = STHC.Living

STHC.CornerShop = STHC.CornerShop or {}
local CS = STHC.CornerShop

STHC.Cities.AddCategory{ id = "xp_cornershop", name = "Corner Shop", icon = "icon16/cart.png", order = 90 }

local it = {
	id = "xp_vending", name = "Vending machine", cat = "xp_cornershop", tab = "cities",
	order = 10, styles = "xp_vending", wall = true, yawStep = 90, arrowLen = 20,
	fp = { 1, 1 }, light = { pos = Vector( 0, 0, 60 ), size = 160, bright = 1, glow = 10 },   -- E lights it up
	hulls = { { -15, -15, 0, 15, 15, 72 } },
	tip = "A drinks machine. E to buy a cola.",
}
LV.Items[ #LV.Items + 1 ] = it           -- ALWAYS append: kinds are saved by position
it.kind  = #LV.Items
it.model = "sthc:living_" .. it.id
LV.KindOf[ it.model ] = it.kind
CS.Kind = it.kind
```

Then add its shape to `LV.PartsData.xp_vending` and its colors to `LV.Styles.xp_vending`. The easiest way is to write a generator like `tools/gen_games_furniture.py`, which imports the base's `tools/gen_living.py` helpers, writes a parts file (`sh_xp_cornershop_parts.lua`) and renders the catalog icon. Open `living/sh_living.lua` to see the part and style formats.

> If you only want to add **existing models** (.mdl files) to the catalog, you don't need any of this: put them in a `models/` folder whose name contains `furniture` or `furnish`, or add `STHC.Furnish.ScanFolders = { "models/mypack/" }`, or add entries to `STHC.Furnish.Items`. Use `F.Names`, `F.SeatModels` and `F.TableModels` to polish them.

### Step 3: E opens a menu

Living pieces are all `sthc_living`, so add options to that class and only show them on your kind:

```lua
-- still in sh_xp_cornershop.lua
local function isMine( ent ) return IsValid( ent ) and ent.KindOrDefault and ent:KindOrDefault() == CS.Kind end

STHC.Interact.AddOptions( "sthc_living", "xp_cornershop", {
	options = function( ent, ply )
		if not isMine( ent ) then return end
		return { { id = "xp_cornershop_buy", arg = "cola", label = "Buy Cola", icon = "icon16/cup.png" } }
	end,
	actions = {
		xp_cornershop_buy = function( ent, ply, arg )
			if not isMine( ent ) then return end
			ent:EmitSound( "buttons/button9.wav" )
			CS.RecordSale( ent, ply, arg )      -- server, see step 4
		end,
	},
} )
```

The server checks the player is within reach before running the action, so you don't have to.

### Step 4: save data with the map

Sales aren't part of any one piece, so keep them in a map-wide section:

```lua
-- sv_xp_cornershop.lua
local CS = STHC.CornerShop
if not CS then return end
CS.Sales = CS.Sales or {}          -- [ "lot:key" ] = count (string keys only)

function CS.RecordSale( ent, ply, arg )
	local key = ent:GetNW2Int( "sthc_furn_lot" ) .. ":" .. ent:GetNW2String( "sthc_furn_key" )
	CS.Sales[ key ] = ( CS.Sales[ key ] or 0 ) + 1
	STHC.Lots.Dirty = true         -- the next autosave writes it
end

hook.Add( "STHC_MapSave",  "XP_CornerShop", function( out ) out.xp_cornershop = { v = 1, sales = CS.Sales } end )
hook.Add( "STHC_MapLoad",  "XP_CornerShop", function( t )
	local s = t.xp_cornershop
	CS.Sales = ( istable( s ) and istable( s.sales ) ) and s.sales or {}
end )
hook.Add( "STHC_MapClear", "XP_CornerShop", function() CS.Sales = {} end )
```

If the data belonged to a lot instead (a shop's name, its opening hours), you would keep it in `lot.data.xp_cornershop`, call `STHC.Lots.MarkDirty( lot, "xp_cornershop" )` after each change, and rebuild anything it spawns in `STHC_LotLoaded`.

### Step 5: a server action with a limit

Anything the build UI asks for goes through an action, validated on the server and optionally limited per player:

```lua
-- sv_xp_cornershop.lua
STHC.Net.RegisterAction( "xp_cornershop_rename", function( ply, data )
	local lot = STHC.Lots.Get( tonumber( data.lot ) or -1 )
	if not lot or not STHC.PlayerCanBuild( ply, lot, "xp_cornershop_rename" ) then
		return STHC.Net.Notify( ply, "You can't change this lot", "error" )
	end
	local name = string.sub( tostring( data.name or "" ), 1, 32 )
	lot.data.xp_cornershop = lot.data.xp_cornershop or {}
	lot.data.xp_cornershop.name = name
	STHC.Lots.MarkDirty( lot, "xp_cornershop" )
end )

STHC.MP.Guards.xp_cornershop_rename = function( ply, lim, data )
	if #tostring( data.name or "" ) == 0 then return "Give the shop a name" end
end
```

On the client: `STHC.Net.SendAction( "xp_cornershop_rename", { lot = lot.id, name = "Kwik Stop" } )`, and listen for `STHC_LotDataUpdated( lot, "xp_cornershop" )` to refresh your UI.

### Step 6: a Settings page

```lua
-- cl_xp_cornershop.lua
CreateClientConVar( "xp_cornershop_glow", "1", true, false )
STHC.Settings.RegisterExpansion{
	id = "xp_cornershop", name = "Corner Shop", pack = "Corner Shop", icon = "icon16/cart.png",
	available = function() return true end,
	build = function( page, ctx )
		-- STHC.Settings.W has Row, Switch, Slider, Stepper, Button, Caption, Header ...
		-- see settings/cl_settings_1_pages.lua for how the built-in pages use them
	end,
}
```

### Step 7 (optional): a game or a computer app

The same pack can ship a console game with `STHC.Games.Register{ ... }` (it shows on every console's menu) or an ST-OS app with `STOS.RegisterApp( ... )` (it shows in every computer's launcher), using the examples in [Games on the TV](#games-on-the-tv) and [ST-OS: working computers](#st-os-working-computers). Keep game rules in plain Lua that doesn't touch GMod functions, so you can test them with LuaJIT outside the game the way the packs' `tools/test_*.py` scripts do.

### Step 8: test it

1. Copy both the base `st_homeconstruct` folder and your pack into `garrysmod/addons/` and start a map. The console line `[Steventechno's Towns & Cities] v1.2.2 loaded, modules: ...` should list your folder.
2. Place the piece, E on it, save with `sthc_save`, change map or run `sthc_load`, and check that everything comes back.
3. Test in a listen server with a second player: the server must refuse anything a client shouldn't be able to do.
4. Remove your pack and load the same save: the base must still load, with your pieces simply missing.

## 13. Conventions checklist

- **Prefixes everywhere.** Folder `xp_<pack>`, net messages `sthc_xp_<pack>_...`, action ids and radial action ids `<pack>_...`, map sections and `lot.data` keys with your folder name.
- **Append, never insert,** into item lists whose index is saved (`LV.Items`, `O.Items`, `F.Sources`).
- **String keys only** in saved tables, and be ready for keys that come back as numbers after a JSON round trip.
- **Data first.** Every entity must be rebuildable from saved data. Rebuild on `STHC_LotLoaded`, map load and cleanup, and offer an admin `<pack>_rebuild` command.
- **Validate on the server.** Use `STHC.PlayerCanBuild` and check every field of every request.
- **Don't cache** `MaxFloors`, catalogs or other modules' tables across a Lua refresh; look them up when you need them, and make registration functions safe to run twice.
- **Don't hard-code UI colors.** Use the skin helpers so your panels follow the player's look and the packs' tab colors.
- **Keep the base unchanged.** Wrap functions and keep the original on the table; check for a feature before adding your own fallback.
- **Be Infmap-safe.** World coordinates in data, frame coordinates only for drawing.
- **Generate content from scripts** (Python generators for shapes, icons, textures and sounds) and keep the scripts out of the Workshop upload with `ignore` in `addon.json`.

## 14. Console commands for developers

| Command | Realm | What it does |
|---|---|---|
| `sthc_save`, `sthc_load` | server (admin) | save or load the map file now |
| `sthc_remove_all confirm`, `sthc_lot_remove <id>` | server (admin) | clear the map, or one lot |
| `sthc_diag`, `sthc_diag_fix`, `sthc_perf` | server | entity counts, repairs, hook timing |
| `sthc_walls_rebuild`, `sthc_roofs_rebuild`, `sthc_stairs_rebuild`, `sthc_elevators_rebuild` | server (admin) | respawn a system's pieces from data |
| `sthc_furnish_rebuild`, `sthc_wallobjects_rebuild`, `sthc_forests_rebuild` | server (admin) | the same for furniture, wall objects, forests |
| `sthc_furnish_debug`, `sthc_furnish_rescan` | both | what Furnish found, and scan again |
| `sthc_lotpack_export "<category>" <packid>` | server (admin) | export saved lots as a stock pack |
| `sthc_living_rebuild_meshes`, `sthc_lights_rebuild_meshes` | client | rebuild drawn meshes after changing parts |
| `sthc_defight 0` | client | turn off the z-fighting fix to compare |
| `sthc_urbs_rail_rebuild`, `sthc_urbs_subway_rebuild`, `sthc_urbs_buses_rebuild` | server (admin) | To The Urbs! respawns |
| `sthc_stos_reset`, `sthc_stos_quota <MB>` | server (admin) | wipe a computer, set its storage |

## 15. Where to read more

In the addon's source folder:

- `ARCHITECTURE.md`: the core contract (grid, lots, permissions, networking, modes, pieces, controls).
- `docs/`: one file per system. For modders the most useful are `FURNISH.md`, `OBJECT_MENUS.md`, `PAINT_CONTRACT.md`, `LIVING.md`, `OUTDOOR.md`, `WALL_OBJECTS.md`, `ELECTRONICS.md`, `GAMES.md`, `STOS.md`, `PLANTS.md`, `ROADS.md`, `WALLS.md`, `ROOFS.md`, `LOTS.md`, `MULTIPLAYER.md`, `INFMAP.md`, `SMOOTH_COLLISION.md`, `LOD.md` and `WIRE.md`.
- The comment block at the top of almost every Lua file, which lists that file's API.
- Each expansion's `README.md`, which ends with a "For other modules" section.

For how everything looks and feels to a player, see the [player manual](https://ffseestevanli-oss.github.io/Steventechno-s-Towns-Cities/manual.html).
