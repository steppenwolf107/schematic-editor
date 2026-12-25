# Schematic Editor

Grid-based editor for schematics and flow diagrams. It is a single HTML file that runs entirely in the browser. Diagrams never leave your device.

## Start

- **Locally:** download `index.html` and open it.
- **As a web page:** publish the repository with GitHub Pages (Settings, Pages, branch `main`, folder `/`). The page then also works offline after the first visit and can be added to the Home Screen on an iPad.

The interface is available in **German and English**. It follows the browser language and can be switched in the View tab or on the right when nothing is selected.

## Functions

The functions are grouped in tabs. A second click on the open tab hides them and leaves more room for the drawing. Undo, redo, the select and move tools and "Add to selection" are in every tab, as is the zoom on the right.

| Tab | Functions |
|---|---|
| Start | Paste, copy, cut, duplicate, delete, text, bold, italic, text size, copy style, select all |
| Insert | Open a symbol set, place text, a frame, an info box or a legend |
| Arrange | Align, equal gaps, same size, rotate, group, lock, order, tidy up, arrange as tree |
| View | Grid, snapping, elevation lines, fit scale, fit, side panels, appearance, language |

## Drawing

| Goal | How |
|---|---|
| Add a symbol | Drag it from the left, or click it and then click the canvas |
| Connect | Drag from a connection point to another symbol |
| Add an aligned, connected symbol | Click a connection point |
| Change an arrow | Select it. The bar shows start, line, thickness, colour, route and end as pictures. A click on the arrow tip opens the choice for that end |
| Join two lines | Drop an arrow end on a line. A T-joint is inserted |
| Move a line segment | Select the arrow and drag the segment |
| Write text | Select a symbol or an arrow and type. This replaces the old text |
| Edit text | Double-click or Enter, finish with Ctrl+Enter or a click outside |
| Copy a style | Select a symbol, click the brush, then click the targets. Esc ends it |
| Change the symbol type | Select it and choose another type on the right. Text and arrows stay |
| Select several | Drag a rectangle, Shift-click, or use the "Add to selection" button |
| Select inside a frame | Shift-drag |

## Diagram types

**New** offers a template for each type. The matching symbol set opens on the left, and every set can be opened or closed there.

| Type | Special features |
|---|---|
| Flow diagram | Basic shapes |
| Hydraulic scheme | Water supply symbols and an elevation scale in m a.s.l. |
| Swimlane process | Lanes with roles, start, end and gateways. "Add lane below" is in the actions of a lane |
| Data model | Classes with attributes, multiplicities at both line ends, inheritance and composition |
| System and data flow | System, database, document, user, cloud |
| Organisation chart | "Arrange as tree" places connected symbols automatically |

### Hydraulic function scheme

- **Elevation scale:** switch on "Show elevations" on the right. Set the elevation of the zero line, the metres per 100 px and, if needed, the lowest and highest line. A symbol with a typed elevation stays at that height and only moves sideways. For pumping stations the elevation is the water level. A reservoir has no typed elevation: the level of its supply reserve (BR) follows from its position on the scale. Drag it or use the arrow keys, in steps of 1 m. The same applies to the water level of a spring.
- **Pressure zone:** upper and lower elevation set the height of the zone. It also works the other way round: drag an edge, a corner or the whole zone and the elevations and static pressures follow in steps of 1 m (hold Alt for values in between). Small sideways movements do not change them, and the alignment tools and "Tidy up" leave them alone. While the elevation lines are hidden, dragging an edge changes its elevation in the ratio of the zone, and moving the zone changes nothing. The fill is the colour of the band. With the water level that supplies the zone, it also shows the static pressure at the upper and lower edge.
- **Water level:** "Water level follows" in the properties of a zone links it to a reservoir or spring. The button with the water level in the bar above the canvas does the same. The water level that supplies the zone and its static pressures then follow whenever the reservoir moves. With several reservoirs, choose one on the right, or select the zone and its reservoir together and use the button. A second click or a typed value removes the link. If the reservoir is deleted, the last level stays.
- **Fit scale** in the View tab sets the lowest and highest elevation line to match the diagram.
- **Reservoir:** 1 to 4 chambers, supply reserve (BR) and fire reserve (LR) per chamber, level of the fire reserve.
- **Pumping station:** water level and 1 to 3 pumps, each with its own connection at the top.
- **Shaft:** a box around fittings. Its contents move with it.
- **Info box:** the first line is the title, further lines are details. A red measure can be added above and below.
- **Status:** existing (blue), planned (red), to be removed (crossed out in red), third party (green). It applies to symbols and lines.
- **Legend:** lists the fittings and states used in the diagram and updates itself.
- **Special text:** `A_{0+3}` lowers, `m^{3}` raises and `~~600~~` strikes through.
- Select two symbols to see the height difference and the static pressure.

Static pressure is the height difference times 0.0981 bar per metre, without head losses.

**Classes:** the first line of the text is the class name, every further line is an attribute.

The water supply symbols follow a sample GWP function scheme. They are not taken from an official symbol standard.

## Text

- The font can be set for the whole diagram, and separately for each symbol and arrow, with size, bold and italic.
- Symbols grow in grid steps when their text no longer fits.
- An SVG shows the chosen font only on devices that have it installed. A PNG always looks the same.

## Arrows

- Arrows go around symbols and jump over each other at crossings. Both can be switched off on the right when nothing is selected.
- A route that you moved by hand is kept as it is. "Reset route" makes it automatic again.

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
| Select tool, move tool | V, H (when nothing is selected) |

## Files

- The current diagram is saved automatically in the browser. Use **Save** to keep it as a `.json` file.
- **Export** creates SVG, PNG (1x, 2x, 4x) or a print view for A4 and A3, which can also be saved as PDF.
- Dark mode flips the lightness of colours on screen only. Files and exports keep the chosen colours.
- The file format is described in section 10 of [SPEC.md](SPEC.md). Examples for all diagram types are in [examples](examples), including a German function scheme.

## Switching apps

Tap the logo at the top left to switch between Feder, Table Editor, Schematic Editor, Slide Editor, Image Editor and R IDE. Your work is stored before the switch. The apps find each other as neighbouring folders on the same address, so the menu does not appear in a single downloaded file. The block between "App switcher start" and "App switcher end" in `index.html` is the same in all six apps.

## Code

There is no build step and no dependency. Everything is in `index.html`. The interface texts are in the `STRINGS` object at the top of the script.
