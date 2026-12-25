# CAD.Like.audio: user manual

This manual uses ASD-STE100 Simplified Technical English.

## Purpose

CAD.Like.audio is a two-dimensional drawing board with true arcs. The same bundle is also the Big Picture schematic of a system. It reads and writes DXF, and it writes IFC and KiCad files.

## Before you start

- A current web browser.
- To develop or build: Node and `npm`.
- For the Blocks palette and the BIM library: a host that serves `/api/bim`.
- For the Big Picture file: WEB.OsApi, which serves `/api/v2/big-picture`.

Without these services, you can still draw. The browser keeps the working copy.

## Start

1. Open `https://cad.like.audio/`, or open `dist/index.html` through the APK.audio portal.
2. Add `#/drawing` for the drawing board, or `#/big-picture` for the schematic.
3. In the Startup Screen, select **New Canvas**, **Browse Files**, **Paste & Create** or the cached drawing.

To develop, run `npm install`, then `npm run dev`. Run `npm run build` to make `dist/`.

## Screen

![Drawing board](../%F0%9F%93%B8Shots/drawing-board.png)

*The drawing board, `#/drawing`, with a new blank drawing.*

![Big Picture](../%F0%9F%93%B8Shots/big-picture.png)

*The Big Picture door, `#/big-picture`, with the repository example `Drawings/big-picture-flow.dxf` open.*

- The menu bar is at the top.
- The tool bar is on the left.
- The **Blocks** palette shows the devices of a project.
- The right side holds the schematic blocks, groups, layers and properties.
- The **Connectors** palette is at the bottom.
- The status bar shows the position, the Virtual Mirror, the grid and the zoom.

## Operate

### Draw

1. Select a tool on the tool bar, or press its key.
2. Click to set the points.
3. Type a value in the input field that shows, then press Enter.
4. Press Esc to stop.
5. Hold Shift for ortho.

| Tool | Key |
|---|---|
| Block | K |
| Break | B |
| Circle 2 Points | 2 |
| Circle 3 Points | 3 |
| Circle | C |
| Ellipse | E |
| Fill / Hatch | H |
| Flow | F |
| Group | G |
| Line Angle | A |
| Orthogonal Line | O |
| Line | L |
| Measure | M |
| Polyline | P |
| Rect | R |
| Select | S |
| Curve | V |
| Mirror | Y |
| Tangent Line | T |
| Text | X |
| Wire | W |

The Parallel tool and the Rotate tool have no working key. Select them on the tool bar.

### Edit and files

1. Press Ctrl+Z to undo.
2. Use Ctrl+X, Ctrl+C and Ctrl+V to cut, copy and paste.
3. Press Ctrl+O to open a DXF file.
4. In the unit dialog, select the source unit, then press **Convert & Open Drawing**.
5. Press Ctrl+S to download DXF.
6. Select **File**, then **Save Model (.ifc + .json)** to save both model files.
7. Select **File**, then **Export KiCad** to make a KiCad project.

**CAUTION: Ctrl+N clears the canvas. Save first.**

### Make a schematic

1. Open `#/big-picture`.
2. Select a block in the schematic list and click the canvas.
3. Press W and click port to port.
4. Press G and drag a box around blocks to group them.
5. Select **File**, then **Save to Big Picture**.

## Troubleshooting

| Problem | Cause | Action |
|---|---|---|
| The Blocks palette says "no BIM here" | No server answers `/api/bim` | Use a host with DATABASE.server.BIM |
| The Big Picture save is refused | Another window saved first (HTTP 409) | Open the Big Picture again, then apply your change |
| The Big Picture panel says the file is unreachable | No `server.py` answers | Continue to work. The browser keeps the session |
| Some entities are missing after Open | The importer does not read them | Read the hint. It lists the skipped types and counts |
| A measurement does not follow the geometry | An opened DIMENSION becomes lines and text | Draw the dimension again |
| The page is blank from a file address | Modules need a web server | Serve `dist/` over HTTP |

## Limits

- Coordinates are millimetres in memory. The unit selector changes only the display.
- A spline and an oval ellipse open as polylines.
- The editor flattens a nested block inside a file block.
- Edges have no colour of their own. They use the layer colour.
- The Big Picture body limit is 4 MB.
- The whole application is one bundle.
