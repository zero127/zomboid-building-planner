# Zomboid Building Planner

A free, single-page planner for Project Zomboid-style houses. Paint floors, walls, doors, windows, fences, gates, stairs and furniture on an isometric grid, then see what materials the build needs.

**[Open the planner](https://zero127.github.io/zomboid-building-planner/)**. It runs in your browser with nothing to install. You can also download `index.html` and open it straight from your computer.

What's new: see the [changelog](CHANGELOG.md).

## How to use it

### Building

1. Pick what to build from the top bar, or press its number key:
   **1** Floor, **2** Wall, **3** Door, **5** Window, **6** Half wall, **7** Fence, **8** Stairs, **9** Furnishing, **0** Gate.
2. Pick a material or piece in the palette on the right. Press **P** to show or hide the palette.
3. Left-click or left-drag on the map to place it.

### Drawing tools

- **B, Brush:** paint wherever you drag.
- **L, Line:** drag a straight run, such as a whole wall.
- **T, Rectangle:** drag a box to fill a floor or wall in a room.

### Erasing

Press **4**, or click the Build/Erase switch. Erase mode only removes the kind of piece you had selected. Choose **Any** in the palette to erase everything. To erase only one thing, middle-click a piece first.

### Turning and placing pieces

- **R** turns the current piece clockwise. **Shift+R** turns it the other way.
- For walls and fences, **R** switches between the two wall directions.
- **C** makes furniture a corner piece.
- Counters join up on their own and make corners where two runs meet. Put a counter on top of another piece and it becomes a wall cabinet.
- Gates and fences have styles at the top of the palette: bars, grid, solid, or a farm gate.

### Getting around

- **Mouse wheel:** zoom.
- **Right-drag**, **middle-drag** or the **arrow keys:** pan.
- **Recenter:** fit the map back on screen.
- **Page Up / Page Down:** go up or down a floor. Floors below show faded underneath.

### Seeing inside

- Hold **Shift** to drop every wall low.
- Hold **Ctrl** to flatten furniture into outlines.
- Turn on **Room cut-away** to lower only the walls in front of the room your mouse is in.

### Handy extras

- **Middle-click** a piece to pick it up as your current tool, with its material, direction and style.
- **Right-click** inside a room to give it a name.
- **Set grid…** resizes the map. A 3×3 picker chooses where your build sits, and a preview shows what is added (green) and cut (red).
- **Undo / Redo:** Ctrl+Z and Ctrl+Y.

### Your palette and materials list

- Click **✎** on any palette entry to change its name, colour, label or size, or to clone it into your own custom piece. **+ Custom** makes a new one.
- The **Recipe** box in that form says what a piece costs, for example `plank*4, nails*8`. For materials it goes by piece type, for example `wall: plank*2, nails*2; floor: plank*1`.
- The **Needed materials** panel adds up everything in your build.

### Saving

- **Save** (Ctrl+S), **Save as…** (Ctrl+Shift+S) and **Open…** (Ctrl+O) use plain JSON files that you keep.
- Your current plan is also remembered by your browser between visits.

---

Lovingly agentic-engineered by a veteran software developer, forever Dungeon Master and user experience professional, with the help of Claude Code. Provided free, with love, to the Zomboid community. If that's a deal breaker, there's a red X in the top corner of your browser.

Original code. Project Zomboid is a trademark of The Indie Stone; this is an unofficial fan tool.
