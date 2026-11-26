[简体中文](战局查看器)

# Match Viewer

The **Live** page and match replays share the same viewer.

![Air battle replay](https://raw.githubusercontent.com/EvergardenRoxy/WarThunder-Plotter-Plus/main/docs/images/match_air.png)

## Reading the map

| Look at | Meaning |
| :--- | :--- |
| Color | yellow = you, green = squad, blue = allies, red = enemies |
| Shape | diamond light tank, circle medium tank, square heavy tank, triangle tank destroyer, circle with cross SPAA, pentagon wheeled vehicle/IFV, hull shape ship, arrow aircraft |
| Line | movement trail, fading with age |
| `×` | crew knocked out (you, squad and allies only); hover for vehicle class and time |
| Large circle / small square | capture zone (colored by owner) / spawn point |

Enemies appear only while spotted; disappearing does not mean destroyed. Hover a unit for its class; replay-rebuilt matches also show the player name and vehicle.

## Playback

- Playbar: play / pause, drag the timeline, speed 0.5×–50× (default 10×).
- **Sortie pills** under the playbar are your spawned vehicles; click one to jump to that spawn.
- Scroll to zoom (50%–500%), drag to pan, double-click to reset.
- Colored ticks on the timeline are battle feed events. Clicking an entry in the feed also seeks; filter by **All / Combat / Awards / Hide leaves**.

## Keyboard shortcuts

| Key | Action |
| :--- | :--- |
| `Space` | Play / pause |
| `←` / `→` | Back / forward 5 s (`Shift` for 15 s) |
| `[` / `]` | Slower / faster |
| `F` | Follow me (released when you drag the map) |
| `B` | Collapse / expand the sidebar (focus mode) |
| `R` or `0` | Reset zoom |
| `L` | Back to live (Live page) |

## Sidebar settings

Trail length (10 s to all), marker size, line width, map darkening, and filters by team, capture zones and spawn points. Settings are saved in your browser.

## Ground map and air map

Ground battles where you flew have two maps, switchable under **Map display** in the right panel: the ground map shows ground units; the air map covers a larger area and shows aircraft while you were in the air view.
