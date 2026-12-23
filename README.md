# Schematic Editor

Grid-based editor for schematics and flow diagrams. It is a single HTML file that runs entirely in the browser. Diagrams never leave your device.

## Start

- **Locally:** download `index.html` and open it.
- **As a web page:** publish the repository with GitHub Pages (Settings, Pages, branch `main`, folder `/`). The page then also works offline after the first visit and can be added to the Home Screen on an iPad.

## Drawing

| Goal | How |
|---|---|
| Add a symbol | Drag it from the left, or click it and then click the canvas |
| Connect | Drag from a connection point to another symbol |
| Add an aligned, connected symbol | Click a connection point |
| Move a line segment | Select the arrow and drag the segment |
| Edit text | Double-click a symbol or an arrow, finish with Ctrl+Enter or a click outside |
| Select several | Drag a rectangle, Shift-click, or use the "Add to selection" button |
| Select inside a frame | Shift-drag |

## Grid and alignment

- Symbols snap to grid points. Their sizes are even multiples of the grid, so edges, centres and connection points all lie on grid points.
- Positions that line up with another symbol attract more strongly than ordinary grid points. Orange lines show matching edges, centres and gaps.
- With several symbols selected, the bar above the canvas aligns them, spaces them evenly or gives them the same size. A locked symbol in the selection stays put and serves as the reference.
- **Tidy up** snaps everything to grid points and puts nearly aligned symbols on a common line. It works on the selection, or on the whole diagram if nothing is selected.
- Hold Alt to place something freely.

## Shortcuts

On macOS and iPadOS, Cmd replaces Ctrl.

| Action | Shortcut |
|---|---|
| Undo, redo | Ctrl+Z, Ctrl+Shift+Z |
| Copy, cut, paste, duplicate | Ctrl+C, Ctrl+X, Ctrl+V, Ctrl+D |
| Select all | Ctrl+A |
| Group, ungroup | Ctrl+G, Ctrl+Shift+G |
| Delete | Delete or Backspace |
| Move by one grid step, by 1 px | Arrow keys, Alt+arrow keys |
| Move the view | Space+drag, mouse wheel, two fingers |
| Zoom | Ctrl+wheel, pinch, + and - |
| Save, open | Ctrl+S, Ctrl+O |
| Edit text | Enter |

## Files

- The current diagram is saved automatically in the browser. Use **Save** to keep it as a `.json` file.
- **Export** creates SVG, PNG (1x, 2x, 4x) or a print view for A4 and A3, which can also be saved as PDF.
- Dark mode flips the lightness of colours on screen only. Files and exports keep the chosen colours.
- The file format is described in section 10 of [SPEC.md](SPEC.md). An example is in [examples](examples/water-supply.json).

## Code

There is no build step and no dependency. Everything is in `index.html`. The interface texts are in the `STRINGS` object at the top of the script.
