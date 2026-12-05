# Zomboid Building Planner

A free, single-page planner for Project Zomboid-style houses. Paint floors, walls, doors, windows, fences, gates, stairs and furniture on an isometric grid, then see what materials the build needs.

**[Open the planner](https://zero127.github.io/zomboid-building-planner/)**. It runs in your browser with nothing to install. You can also download `index.html` and open it straight from your computer.

What's new: see the [changelog](CHANGELOG.md).

## How to use it

### Building

1. Pick what to build from the floating build palette on the left, or press its key (shown in each button's corner):
   **1** Floor, **2** Wall, **3** Door, **4** Window, **5** Half wall, **6** Fence, **7** Gate, **8** Stairs, **9** Room edge, **F** Furnishings.
   **F** opens a menu beside the build palette with every furnishing, grouped by room (Bedroom, Bathroom, Kitchen, Dining, Common, Laundry, Storage, Garage, Outdoor, Vanilla utilities, Custom buildings). Click a group name to fold it away, or use **Collapse all** / **Expand all** at the top (also in the side panel). Type in the filter box at the top to narrow the list by name, label or group; Enter picks the first match and Esc clears the filter. Pick a piece and the menu closes. Esc or a click elsewhere also closes it.
2. Pick a material or piece in the palette on the right. Press **P** to show or hide the palette.
3. Left-click or left-drag on the map to place it.

The build palette floats: drag it by the dots at the top to move it, and double-click the dots to put it back.

### Drawing tools

- **B, Brush:** paint wherever you drag.
- **L, Line:** drag a straight run, such as a whole wall.
- **T, Rectangle:** drag a box to fill a floor or wall in a room.
- **G, Fill** (paint bucket, floors only): floors the whole room under the pointer, up to its walls, doors, windows, half walls, fences, gates and room edges. The area lights up before you click.

### Erasing

Press **E**, or click the hammer/eraser buttons. Erase mode only removes the kind of piece you had selected. Choose **Any** in the palette to erase everything. To erase only one thing, middle-click a piece first. While erasing, the **dynamite** button clears the whole floor.

### Turning and placing pieces

- **R** turns the current piece clockwise. **Shift+R** turns it the other way.
- For walls and fences, **R** switches between the two wall directions.
- **C** makes furniture a corner piece.
- Every piece faces the way the arrow on the floor under it points while you place it. Counters join into runs and make corners where two runs meet, but never across a wall, door, window, fence or room edge.
- **Cupboard** (Kitchen) hangs on the wall in the top slot, over a counter or over open floor. Click it again to take it down.
- **Wall shelf** (Storage and Garage) hangs in the same top slot: two black shelves.
- Counters, cupboards and the kitchen sink have three colours: **Top**, **Body** and **Fittings** (the door knobs), set at the top of the palette when a counter is picked. The default is wood. Middle-click a counter to pick its colours up. The last three colour trios you placed show as dots under **Recent**, one click to reuse.
- Turn off **Auto counter corners** in Settings to place counters by hand: **R** aims them and **C** makes a corner piece, which shows both of its fronts.
- Gates and fences have styles at the top of the palette: bars, grid, solid, or a farm gate.

### Getting around

- **Mouse wheel:** zoom.
- **Right-drag**, **middle-drag** or the **arrow keys:** pan.
- **Recenter view** (in Settings): fit the map back on screen.
- **Page Up / Page Down**, the arrow buttons at the bottom of the build palette, or hold **Ctrl** or **Shift** and roll the **mouse wheel**: go up or down a floor. Floors below show faded underneath. The wheel shortcut can be turned off in Settings.

### Seeing inside

- Hold **Shift** to drop every wall low. Fences and gates stay up, since you can see through them.
- Hold **Ctrl** to flatten furniture into outlines.
- Press **U** (or tick **Generator ranges** in Settings) to show how far each generator powers (filled circle) and how far it can be heard (dashed ring), for generators within 3 floors. The ranges also show while you're placing a generator. The power radius is a sandbox setting, so you can set your own radius and floor reach under **Power radius** in Settings. It's saved with the plan.
- Hold **Alt** to see the other floors as thin outlines where they sit: floors above in blue, floors below in orange.
- Turn on **Room cut-away** to lower only the walls in front of the room your mouse is in. Furniture from rooms in front of it turns into faint outlines, so only that room shows.

### Handy extras

- **Middle-click** a piece to pick it up as your current tool, with its material, direction and style.
- **Right-click** a tile to label it, such as "Kitchen". The label sits on that tile.
- **Room edge** (9) is an invisible wall, drawn as a dashed line. Use it to split an open-plan floor into rooms, so the room cut-away treats each side on its own. It isn't counted as material.
- **Set grid…** (in Settings) resizes the map. A 3×3 picker chooses where your build sits, and a preview shows what is added (green) and cut (red).
- **Undo / Redo:** Ctrl+Z and Ctrl+Y, or the two arrows at the bottom of the build palette.
- **Build title, map coordinates and town:** type them at the top of the side panel. They're saved with the plan. Tick **Show title on the map** to show them at the top of the map and on exported pictures.

### Your palette and materials list

- Click **✎** on any palette entry to change its name, colour, label, group or size, or to clone it into your own custom piece. **+ Custom** makes a new one, filed under **Custom buildings**. Size sets how many tiles one piece covers, such as 3 × 2. **Also in** lists the piece under more groups too, for example `Storage`.
- **Vanilla utilities** has Build 42 workstations: furnace, forge, anvil, kilns, charcoal pit, pottery wheel, rain collector (a barrel with water in the top), composter, and blue, red and yellow generators. Their sizes and recipes come from fan wikis, so check them in game and adjust with ✎.
- **Glass (modded)** walls are drawn see-through. Glass walls need a mod in the game. Any custom material can be made see-through with its **See-through (glass)** option.
- Floor materials have a **Floor pattern** option (Wood planks, Tiles, Small tiles or Checker). Wood planks also draws vertical boards on walls; the built-in Wood uses it. The built-in **Tile** floor uses it; change its colour with ✎.
- The **Recipe** box in that form says what a piece costs, for example `plank*4, nails*8`. For materials it goes by piece type, for example `wall: plank*2, nails*2; floor: plank*1`.
- The **Needed materials** panel adds up everything in your build.
- **Export catalog** (in Settings) saves your custom materials and furnishings, plus your edits to built-in ones, as a file. **Import catalog…** adds them to another plan; pieces you already have keep their settings.
- If a plan has a piece this version doesn't know, it shows as a white cube with the piece's name on top, and stays in the save as it was. Unknown materials show white.

### The side panel and Settings

- The tab with the paint palette on the side panel cycles three ways: **PIN** (always open), **PEEK** (hidden, opens while your mouse is over it and closes a second after you leave) and **OFF** (stays hidden). **P** does the same.
- **Settings** (top right of the panel) opens a pop-up with file, map size, view options, mod options and export. Esc or a click outside closes it.

### Exporting pictures

In **Settings**, under Export:

- **Floor pictures** saves a PNG of each floor that has something built on it, in this view, with walls cut low so every room shows.
- **Blueprints** saves a black and white, square top-down plan of each floor: walls, doors with their swing, windows, stairs with an UP arrow, furnishings with their labels, and room names. Every floor uses the same frame, so they line up.

Your browser may ask to allow several downloads at once.

### Saving

- **Save** (Ctrl+S), **Save as…** (Ctrl+Shift+S) and **Open…** (Ctrl+O) use plain JSON files that you keep. The floppy and down-arrow buttons at the top of the side panel are Save and Save as… (download a copy); the gear beside them opens Settings.
- Your current plan is also remembered by your browser between visits.

---

Lovingly agentic-engineered by a veteran software developer, forever Dungeon Master and user experience professional, with the help of Claude Code. Provided free, with love, to the Zomboid community. If that's a deal breaker, there's a red X in the top corner of your browser.

Original code. Project Zomboid is a trademark of The Indie Stone; this is an unofficial fan tool.
