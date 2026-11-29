# Player manual

`MANUAL.md` is the full player manual for Steventechno's Towns & Cities, checked against build 364, Towns & Cities 1.2.2 (lua, docs/ and changelogs in st_homeconstruct/, plus the Games n' Fun 067 README in expansions/games/). To The Urbs! is left out until it's released. One file, twelve numbered sections, so it can be split per page if the site wants that.

## Screenshot placeholders

Each placeholder in MANUAL.md is a blockquote line starting `> 📷 **Screenshot needed:**` with a file name under `screenshots/` and what the shot should show. Replace the line with `![caption](screenshots/<id>.png)` once the picture exists. IDs reuse the website's names where one exists, and the manual also looks in `img/shots/`, so a screenshot dropped in for the site fills the manual's slot of the same name too (slide shows included).

- `screenshots/start-spawnmenu.png`. The spawn menu Tools tab with Construction → Steventechno's Towns & Cities selected.
- `screenshots/start-first-house.png`. A finished first house: walls, windows, a gable roof and a painted outside.
- `screenshots/ui-overview.png`. The Build interface with the tab strip, rail, corner block and top bar labeled.
- `screenshots/ui-hand.png`. A sofa in the hand as a green ghost, with the cursor hint text.
- `screenshots/build-wallview.png`. The same house in Walls up, Cutaway and Walls down.
- `screenshots/build-split.png`. The Wall paint tab open, with Fill, Paint side and the texture picker.
- `screenshots/build-lots.png`. A new lot being dragged out as a green grid.
- `screenshots/build-walls.png`. A room being drawn with Shift+drag, the green ghost showing its size.
- `screenshots/build-garage.png`. A 6-tile garage door half open, with the width slider in the Doors panel.
- `screenshots/build-window-heights.png`. Windows at different heights, and a window turned 45° in the wall.
- `screenshots/build-stairs.png`. Stairs placed between two floors with the blue arrival square, and an elevator shaft.
- `screenshots/build-pools.png`. A backyard with a shallow pool, and a basement shown through the ground while the Basement tool is open.
- `screenshots/build-roofs.png`. An L-shaped house with two overlapping gable roofs and a lean-to porch.
- `screenshots/cities-roads.png`. A crossroads, a curved road joining two offset roads, and a driveway into a lot.
- `screenshots/build-lotlib.png`. The Lots tab with saved lot tiles and a saved house as a ghost being placed.
- `screenshots/furnish-sources.png`. Home Furnishings open on Living Room, with the source headers in the grid and the room list on the left.
- `screenshots/cities-clubs.png`. A club with the light-up dance floor, a runway with a dance pole, the bar and the DJ booth.
- `screenshots/furnish-styles.png`. The style card for a sofa: turning preview and color swatches.
- `screenshots/furnish-wall.png`. A painting being hung, with the Low / Middle / High / Top height snap.
- `screenshots/settings-panel.png`. The Settings window on the Performance page, with the section list on the left.
- `screenshots/settings-lothiding.png`. A town seen from far away with Lot Hiding on Low Detail: far houses as simple shapes.
- `screenshots/mp-limits.png`. The admin Limits window listing players with Unlock / Lock buttons.
- `screenshots/mp-preview.png`. Another player's wall drag shown in blue with their name over it.
- `screenshots/gnf-arcade.png`. A game room with a row of arcade cabinets, a pinball machine and a pool table, and two players on the couch playing a split-screen console game on the TV.

## Links still to fill in

Workshop links for this addon, the OST, the Electronics Pack, House Pack 3 and Buildings Pack 2.0 are named but not linked (their ids aren't in the project). Furniture Pack Extended (455282752) and Classic (106229933) are known.

## Small mismatches found in the addon while writing (not changed; noted at build 258, not all re-checked at 324)

- The tool's spawn-menu panel says "Home re-centers"; the camera actually re-centers with H (Home steps the wall view). `lua/weapons/gmod_tool/stools/st_homeconstruct.lua`
- The same panel says floors "1 to 8"; it's up to 16 when an admin raises Max floors.
- docs/STAIRS.md and docs/FLOORS.md still describe Paint buttons on the Stairs tab and foundation Edges; painting moved to the PAINT column.
- The addon's own README.md still lists shop and club pieces under Build → Cities and Furnish → Towns & Cities; they're in Furnish → Public Furnishings and Home Furnishings. docs/FURNISH.md still describes one Furnish tab per source; it's now Home Furnishings with source headers.
- docs/WALLS.md still describes three window heights (Low, Default, High); windows have 10 height levels.

## Build 324 update

Added: the Active Lot and the redesigned Performance page, lot preview style, Move lot, lot categories and stock lots, diagonal wall changes, walls cut under roofs and walls at B1, roof joining, ridge heights and Half Gable, the Ceilings tool, Settings → Keybinds, the L / Shift+L / O / hotbar keys, Shift+wheel resizing, the warning banner, half-grid furniture snapping, hand cursors, the light switch color and intensity menu, door sounds, window widths and outside decorations, the dining room set, flags, diagonal fences, new fence styles and wide gates, the backsplash, 32x32 pools, Wiremod, interior shading, radial menus, Decent Vehicle support. The To The Urbs! section was taken out (not released yet) and replaced by a Games n' Fun section (console, PC and arcade games, game tables, game lights, its settings).

## Build 364 update (1.2.2)

Added: Free Look (C) and the live ceiling preview, roofs trimming to diagonal walls, ridge height on [ ] and Alt+wheel, picking up a placed roof, roof cut-outs and Adjust, lot Trash, the Forest tool, Plants & Trees (32 plants), curtains and archways 1 to 8 tiles wide, the new 1x window lineup (old 2- and 3-tile styles removed), Alt+wheel window height and picture frame size, right-click deleting in every placing tool, per-song Build / Furnish / Both / Off, the music fade on F2 / F3, a Computers (ST-OS) section, Settings renamed to Graphics and Performance with Custom lighting system, Tree LOD and Room hiding, furniture batching, Decent Vehicle built in (Settings → Vehicles), Infmap support, and Grand Vehicular Thief 6 in the Games n' Fun section.

Still out of date in the addon's own docs (not changed): docs/BASEMENTS.md still says a turned saved lot drops its basement (fixed, see docs/LOTS.md).
