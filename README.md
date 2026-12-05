# Zomboid Building Planner

For openness, and transparency sake: lovingly agentic-engineered by a veteran software developer, forever Dungeon Master and user experience professional, with the help of Claude Code. Provided free, with love, to the Zomboid community. If that's a deal breaker, there's a red X in the top corner of your browser.

A free, single-page planner for Project Zomboid-style houses. Paint floors, walls, doors, windows, fences, gates, stairs and furniture on an isometric grid, then see what materials the build needs.

**[Open the planner](https://zero127.github.io/zomboid-building-planner/)**. It runs in your browser with nothing to install. You can also download `index.html` and open it straight from your computer.

What's new: see the [changelog](CHANGELOG.md).

### Other planners

- If this tool isn't for you and you want something more robust. try this one: its impressive as hell [pzdecorator.org](https://pzdecorator.org)
- If this tool isn't for you and you want something more light weight, try this, its what inspired me to make this. Used the hell out of it til I wanted a bit more. [pzbaseplanner.com](https://pzbaseplanner.com/)

## How to use it

### Building

1. Pick what to build from the floating build palette on the left, or press its key (shown in each button's corner):
   **1** Floor, **2** Wall, **3** Door, **4** Window, **5** Half wall, **6** Fence, **7** Gate, **8** Stairs, **9** Room edge, **F** Furnishings.
   **F** opens a menu beside the build palette with every furnishing, grouped by room (Bedroom, Bathroom, Kitchen, Dining, Common, Decorations, Laundry, Storage, Garage, Outdoor, Farming, Smithing, Pottery, Crafting, Utilities, Custom buildings). Click a group name to fold it away, or use **Collapse all** / **Expand all** at the top (also in the side panel). Type in the filter box at the top to narrow the list by name, label or group; Enter picks the first match and Esc clears the filter. Pick a piece and the menu closes. Esc or a click elsewhere also closes it.
2. Pick a material or piece in the palette on the right. Press **P** to show or hide the palette.
3. Left-click or left-drag on the map to place it.

The build palette floats: drag it by the striped bar at the top to move it, and double-click the bar to put it back. The − and + buttons under the bar make the palette smaller or bigger.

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
- Every piece faces the way the arrow on the floor under it points while you place it. Counters join into runs and make a corner where two runs meet in an L facing at 90 degrees to each other (back-to-back rows stay straight), but never across a wall, door, window, fence or room edge.
- **Cupboard** (Kitchen) hangs on the wall in the top slot, over a counter or over open floor. Click it again to take it down.
- **Wall shelf** (Storage and Garage) hangs in the same top slot: two black shelves.
- **Ladder** (Common) goes only against a wall and turns itself to face away from it. It opens the floor above, and its two tips show there. **Ladder (2 floors)** and **(3 floors)** climb through more floors. Below ground the earth counts as a wall.
- Counters, cupboards and the kitchen sink have three colours: **Top**, **Body** and **Fittings** (the door knobs), set at the top of the palette when a counter is picked. The default is wood. Middle-click a counter to pick its colours up. The last three colour trios you placed show as dots under **Recent**, one click to reuse.
- Turn off **Auto counter corners** in Options (Map & view) to place counters by hand: pick **Counter (corner)** (Kitchen) for a corner cabinet, which shows both of its fronts, or the regular counter, and aim either with **R**.
- Gates and fences have styles at the top of the palette: bars, grid, solid, or a farm gate.
- Doors come in wood, steel and scrap, plus **No door** (the dashed outline): an empty doorway, the opening with no door in it.

### Getting around

- **Mouse wheel:** zoom.
- **Right-drag**, **middle-drag** or the **arrow keys:** pan.
- **Recenter view** (in Options): fit the map back on screen.
- **Page Up / Page Down**, the arrow buttons at the bottom of the build palette, or hold **Ctrl** or **Shift** and roll the **mouse wheel**: go up or down a floor. Floors below show faded underneath. The wheel shortcut can be turned off in Options. Tick **Show the floor above** (Options, Map & view) to see the floor overhead as a faint shape floating over the one you're on.

### Seeing inside

- Hold **Shift** to drop every wall low. Fences and gates stay up, since you can see through them.
- Hold **Ctrl** to flatten furniture into outlines.
- Press **U** (or tick **Generator ranges** in Options, Sandbox) to show how far each generator powers (filled circle) and how far it can be heard (dashed ring), for generators within 3 floors. The ranges also show while you're placing a generator. The power radius is a sandbox setting, so you can set your own radius and floor reach under **Power radius** in Options. It's saved with the plan.
- Hold **Alt** to see the other floors as thin outlines where they sit: floors above in blue, floors below in orange.
- Turn on **Room cut-away** to lower only the walls in front of the room your mouse is in. Furniture from rooms in front of it turns into faint outlines, so only that room shows.

### Handy extras

- **Middle-click** a piece to pick it up as your current tool, with its material, direction and style.
- **Right-click** a tile to label it, such as "Kitchen". The label sits on that tile.
- **Room edge** (9) is an invisible wall, drawn as a dashed line. Use it to split an open-plan floor into rooms, so the room cut-away treats each side on its own. It isn't counted as material.
- **Set grid…** (in Options, Map & view) resizes the map. A 3×3 picker chooses where your build sits, and a preview shows what is added (green) and cut (red).
- **Undo / Redo:** Ctrl+Z and Ctrl+Y, or the two arrows at the bottom of the build palette.
- **Build title, map coordinates and town:** type them at the top of the side panel. They're saved with the plan. Tick **Show title on the map** to show them at the top of the map and on exported pictures.

### Your palette and materials list

- Click **✎** on any palette entry to change its name, colour, label, group or size, or to clone it into your own custom piece. **+ Custom** makes a new one, filed under **Custom buildings**. Size sets how many tiles one piece covers, such as 3 × 2. **Also in** lists the piece under more groups too, for example `Storage`.
- The Build 42 workstations are sorted by craft. **Smithing**: forges, furnaces, anvil, grindstone, charcoal pit, dome kiln and burn barrel. **Pottery**: kilns, pottery wheel and bench, amphora. **Farming**: chicken hutch, composter, plant drying racks, butter churn. **Crafting**: spinning wheel and leather drying racks. **Utilities**: blue, red and yellow generators. Their sizes and recipes come from fan wikis, so check them in game and adjust with ✎.
- **Outdoor** also has a green trash can, a 1×2 dumpster (recolour it with ✎) and rain collectors. Pick a rain collector, then use the switches above the palette to make it round or square, wood or metal.
- **Glass (modded)** walls are drawn see-through. Glass walls need a mod in the game. Any custom material can be made see-through with its **See-through (glass)** option.
- Floor materials have a **Floor pattern** option (Wood planks, Tiles, Small tiles or Checker). Wood planks also draws vertical boards on walls; the built-in Wood uses it. The built-in **Tile** floor uses it; change its colour with ✎.
- The **Recipe** box in that form says what a piece costs, for example `plank*4, nails*8`. For materials it goes by piece type, for example `wall: plank*2, nails*2; floor: plank*1`.
- The **Needed materials** panel adds up everything in your build.
- **Export catalog** (in Options, Your catalog) saves your custom materials and furnishings, plus your edits to built-in ones, as a file. **Import catalog…** adds them to another plan; pieces you already have keep their settings.
- If a plan has a piece this version doesn't know, it shows as a white cube with the piece's name on top, and stays in the save as it was. Unknown materials show white.

### The side panel and Options

- The tab with the paint palette on the side panel cycles three ways: **PIN** (always open), **PEEK** (hidden, opens while your mouse is over it and closes a second after you leave) and **OFF** (stays hidden). **P** does the same.
- **Options** (the gear, top right) opens a pop-up with tabs down the left: Map & view, Interface, Mods, Sandbox, Export, Your catalog, Storage and Credits. Roll the mouse wheel over the tabs to step through them. Hover any option for a tip on what it does. Esc or a click outside closes it.
- The **i** button (bottom left) cycles the tips panel: hidden (the default), a one-line summary of the plan, then every control in three columns. Drag the **i** to move it, double-click it to put it back.

### Exporting pictures

In **Options**, under Export:

- **Floor pictures** saves a PNG of each floor that has something built on it, in this view, with walls cut low so every room shows.
- **Blueprints** saves a black and white, square top-down plan of each floor: walls, doors with their swing, windows, stairs with an UP arrow, furnishings with their labels, and room names. Every floor uses the same frame, so they line up.

Pictures carry a title block (build name, town and map coordinates) that you can show always, only on exports, or never, and your name as author if you add it. A thin bar under each picture says where the planner lives, so people who see it can find it; you can turn that off.

Your browser may ask to allow several downloads at once.

### Saving

- **Save** (Ctrl+S), **Save as…** (Ctrl+Shift+S) and **Open…** (Ctrl+O) use plain JSON files that you keep. The buttons at the top right are Load, Save and Download (these two show up once there's something to save), Download blueprints, and the gear, which opens **Options**.
- Your current plan and your settings are also remembered by your browser between visits, in its local storage only. Turn that off or clear it under Options → Storage.

---

Original code. Project Zomboid is a trademark of The Indie Stone; this is an unofficial fan tool.
