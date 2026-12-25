# Specification: Grid-based Schematic and Flow Diagram Editor

## 1. Goal
A browser-based editor for schematics and flow diagrams. Symbols sit on grid points, and arrows snap to defined connection points and stay attached when symbols move. The tool runs entirely client-side and can be hosted on GitHub Pages.

## 2. Technical constraints
- One self-contained `index.html` with inline CSS and JavaScript
- Vanilla JavaScript, no framework, no build step, no CDN dependencies
- SVG for rendering
- No backend, no login, no tracking. Diagrams never leave the device
- Works offline after the first load (service worker and web app manifest)
- Current versions of Chrome, Edge, Firefox and Safari, including iPadOS
- Mouse, keyboard, touch and pen input via Pointer Events
- Layout works from an 11-inch tablet up to a 4K monitor

## 3. Canvas and grid
- Infinite canvas with pan and zoom (10 % to 400 %)
- Zoom centres on the cursor or the pinch position
- Grid size selectable: 10, 20 (default) or 40 px
- Grid can be shown or hidden, and snapping switched on or off separately
- Holding Alt disables snapping temporarily
- Commands: zoom to fit, zoom to selection, reset to 100 %

### Snapping to grid points
- Symbols snap to grid points when they are inserted, moved, resized or pasted
- Width and height are even multiples of the grid size, so corners, centres and centre connection points all lie on grid points
- When snapping is switched on or the grid size changes, the tool offers to snap symbols that are off the grid

## 4. Symbols
- Rectangle, rounded rectangle, ellipse, diamond, parallelogram, cylinder, hexagon, plain text, and frame with title
- Insert by dragging from the palette, or by selecting a symbol and clicking on the canvas
- Move, resize, duplicate, delete, lock, group, bring forward, send backward
- Moving a frame also moves the symbols that lie completely inside it
- Typing on a selected symbol or arrow replaces its text. Double-click or Enter edits it. Text wraps and supports multiple lines
- Symbols grow in even grid steps until their text fits. Their centre stays in place
- The type of a symbol can be changed. Text and arrows are kept
- A style can be copied from one symbol to others, or from one arrow to others
- Properties: fill, border colour, border width, border style, text colour, font, size, bold, italic, text alignment
- Fonts: Arial, Verdana, Georgia, Times New Roman, Courier New, system font. A default applies to the whole diagram

## 5. Connection points
- Every symbol except plain text has at least 4 points: top, right, bottom and left centre
- Rectangles, rounded rectangles and frames can have 1 to 5 evenly spaced points per side
- Points lie on grid positions where the symbol size allows it
- Points appear on hover, on selection and while an arrow is being drawn
- Snap radius: 12 screen pixels for mouse, 24 for touch, independent of zoom
- The active snap target is clearly highlighted
- Several arrows can share one point
- Clicking a point adds an aligned symbol of the same type, already connected

## 6. Arrows
- Drag from a connection point to another point to create an arrow
- Dropping on a symbol's body connects to its nearest point
- Dropping on empty canvas creates a free end snapped to the grid
- Attached ends follow when a symbol is moved or resized
- Either end can be dragged to another point later
- Routing: orthogonal (default), straight or curved
- Orthogonal arrows run along grid lines and leave the symbol perpendicular to its side
- Orthogonal arrows go around all symbols except frames, lanes and plain text, as far as a free path exists. This can be switched off
- Horizontal lines jump over vertical lines at crossings, except between arrows that share a connection point. This can be switched off
- Segments can be moved manually. A command resets the route to automatic
- Line ends for start and end: none, open, filled, hollow triangle, diamond, hollow diamond, circle, bar (one), crow's foot (many)
- Line styles: solid, dashed, dotted. Colour and width are adjustable
- Optional label that can be moved along the line, and short texts at both ends
- Start, end, line style, thickness, colour and route are chosen from pictures, in the bar above the canvas and on the right. Clicking an arrow end opens the choice for that end
- An arrow end dropped on another line joins it with a T-joint
- Lines that start at a water supply symbol are pipes: blue, without an arrowhead
- Deleting a symbol also deletes its attached arrows, in a single undo step

### Diagram types
Each type has its own symbol set that can be opened and closed in the palette, and a template under New.
- **Hydraulic function scheme:** pressure zone, reservoir, spring, pumping station, pump, check valve, water meter, fire flap, pressure reducer, valve, hydrant, T-joint, shaft, info box, legend. Fittings can be rotated in quarter turns
  - Elevation scale with zero line, metres per 100 px and optional limits. Exports show it as a ladder on both sides
  - The level of a reservoir is the upper edge of its supply reserve (BR). It is not typed but follows from the position on the scale, in steps of 1 m when snapping is on. A change of size or scale keeps it, and the level of the fire reserve moves along
  - The same applies to a spring, whose level is its water level
  - While the elevation lines are hidden, the stated levels stay as they are. Showing the lines sets them from the position. Small reservoirs show their level next to the symbol
  - A symbol with an elevation keeps its height. A pressure zone gets its height from its upper and lower elevation. Dragging an edge, a corner or the zone by hand changes these elevations in steps of 1 m, alignment tools do not. With hidden elevation lines a dragged edge changes its elevation in the ratio of the zone
  - Static pressure: 0.0981 bar per metre of height difference, for zones and for two selected symbols
  - Status for symbols and lines: existing, planned, to be removed, third party
  - The legend lists the fittings and states in use
- **Swimlane process:** lanes with a role, start, end, exclusive and parallel gateway, document. Moving a lane moves its contents. A new lane can be added below and moves the lower lanes down
- **Data model:** classes with attributes, multiplicities, inheritance, aggregation and composition
- **System and data flow:** system, database, document, user, cloud
- **Organisation chart:** automatic tree layout from top to bottom or from left to right, also for any other connected symbols

## 7. Alignment
- Guides appear when edges or centres line up with other symbols, or when gaps are equal
- Aligned positions attract more strongly than ordinary grid points
- Align left, centre, right, top, middle, bottom
- Distribute horizontally and vertically with equal gaps on the grid
- Give several symbols the same size
- A locked symbol in the selection serves as the reference for the others
- A group counts as one unit
- Tidy up: snaps symbols to grid points and puts nearly aligned symbols on a common line, for the selection or the whole diagram

## 8. Editing
- Multi-selection with Shift-click, selection rectangle and a button for touch
- Undo and redo with at least 100 steps. One drag equals one step
- Copy and paste keeps arrows between the copied symbols

| Action | Shortcut |
|---|---|
| Undo, redo | Ctrl+Z, Ctrl+Shift+Z |
| Copy, paste, duplicate | Ctrl+C, Ctrl+V, Ctrl+D |
| Select all | Ctrl+A |
| Delete | Delete or Backspace |
| Move by one grid step | Arrow keys |
| Move by 1 px | Alt+arrow keys |
| Pan | Space+drag |
| Save file | Ctrl+S |

On macOS and iPadOS, Cmd replaces Ctrl. Shortcuts are inactive during text editing. Every function is also reachable without a keyboard.

## 9. User interface, saving and export
- Functions at the top in the tabs Start, Insert, Arrange, Water and View, which can be folded away, symbol palette on the left, canvas in the centre, properties on the right
- Side panels can be collapsed
- Light and dark mode, following the system setting with manual override
- Touch targets of at least 44 x 44 px in the toolbar, the palette and the panels
- UI languages: German (Swiss spelling) and English, following the browser with manual override. All texts are in one central object so that other languages can be added
- Autosave in the browser (IndexedDB), restored on the next visit
- Save and open diagrams as `.json` files
- Invalid files show a clear error and leave the current diagram unchanged
- Imported text is always treated as text, never as HTML
- Export as SVG and as PNG (1x, 2x, 4x)
- Export options: whole diagram or selection, margin, transparent or white background
- The grid, handles and connection points are never exported
- Print view for A4 and A3, portrait and landscape

## 10. Data model
```json
{
  "version": 2,
  "title": "Example",
  "font": "arial",
  "options": { "jumps": true, "avoid": true },
  "scale": { "on": false, "base": 500, "per": 25 },
  "grid": { "size": 20, "visible": true, "snap": true },
  "nodes": [
    { "id": "n1", "type": "rect", "x": 100, "y": 100, "w": 160, "h": 80,
      "label": "Start", "ports": { "top": 1, "right": 1, "bottom": 1, "left": 1 },
      "style": { "fill": "#ffffff", "stroke": "#1f2937", "width": 1.5, "dash": "solid",
                 "text": "#1f2937", "size": 14, "align": "center" } },
    { "id": "n2", "type": "diamond", "x": 360, "y": 100, "w": 160, "h": 80,
      "label": "Check" }
  ],
  "edges": [
    { "id": "e1",
      "from": { "node": "n1", "side": "right", "index": 0 },
      "to": { "node": "n2", "side": "left", "index": 0 },
      "routing": "orthogonal", "waypoints": [], "label": "",
      "style": { "stroke": "#1f2937", "width": 1.5, "dash": "solid",
                 "startHead": "none", "endHead": "filled" } }
  ]
}
```
- `type`: `rect`, `round`, `ellipse`, `diamond`, `para`, `cylinder`, `hexagon`, `text`, `frame`, `reservoir`, `spring`, `well`, `pump`, `valve`, `prv`, `check`, `meter`, `hydrant`, `lane`, `start`, `end`, `gateX`, `gateP`, `doc`, `class`, `system`, `actor` or `cloud`
- Further types: `zone`, `shaft`, `info`, `fireflap`, `joint` and `legend`
- `status` on nodes and edges: `existing`, `planned`, `removed` or `third`
- `elevLow` and `head` belong to a `zone`, `chambers`, `br`, `lr` and `elevLR` to a `reservoir`, `pumps` to a `well`, `note` and `note2` to an `info`
- `headFrom` on a `zone` is the id of the reservoir or spring whose level sets `head`
- `scale.lo` and `scale.hi` limit the elevation lines and can be null
- Inline marks in texts: `_{low}`, `^{high}`, `~~struck through~~`
- `font`: `arial`, `verdana`, `georgia`, `times`, `courier` or `system`. In a `style`, an empty value means the font of the diagram. `bold` and `italic` are true or false
- `scale`: `base` is the elevation in metres at y = 0, `per` is metres per 100 px
- `elev` on a node is its fixed elevation, `rot` (1 to 3) its quarter turns, `labelSide` the label position of small symbols
- `fromLabel` and `toLabel` are the short texts at the ends of an arrow
- In a `class`, the first line of `label` is the name and every further line an attribute
- A free arrow end stores `{ "x": 0, "y": 0 }` instead of a node reference
- `waypoints` holds the corner points of a manually changed route. `firstDir` (`h` or `v`) then gives the direction of its first segment
- `labelPos` (0 to 1) is the label position along the line. Without it the label sits automatically
- `locked` and `group` are optional on nodes
- Missing styles and connection point counts are filled with defaults
- Colours are six-digit hex values or `none`
- Files of version 1 can still be opened

## 11. Performance
- Smooth dragging (target 60 fps) with 200 symbols and 300 arrows
- During a drag, only the affected symbols and arrows are redrawn

## 12. Repository
- Can be published with GitHub Pages from the `main` branch
- All paths are relative so the tool works in a repository subfolder
- The service worker cache is versioned so updates reach users

## 13. Not part of version 1
- Real-time collaboration and cloud storage
- Automatic layout other than the tree layout
- Separating lines that run on top of each other
- Gantt charts, Sankey diagrams and longitudinal pipe profiles
- Import from Visio or draw.io
- Electrical or hydraulic simulation

## 14. Acceptance criteria
1. A symbol dropped on the canvas lands exactly on the grid, with its corners and its centre.
2. An arrow end released within the snap radius attaches to the point.
3. Attached arrows stay connected when a symbol is moved or resized.
4. Orthogonal arrows contain only horizontal and vertical segments.
5. Saving and reopening a file produces an identical diagram.
6. Undo fully reverses every editing action.
7. An SVG export opens correctly in a browser and in Inkscape.
8. All core functions work on an iPad by touch alone.
9. The tool opens and works without an internet connection after one visit.
10. Aligning, distributing and tidying up leave symbols on grid points.
