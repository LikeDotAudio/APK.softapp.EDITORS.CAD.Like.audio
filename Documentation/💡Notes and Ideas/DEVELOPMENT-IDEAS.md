# Design ideas in CAD.Like.audio

These ideas are visible in the code, comments and history. Roadmap items live only in the root `roadmap.htm`. The older note [3D canvas](3D%20canvas.md) stays as filed.

## The CAD is a host and a guest

The same `host@1` protocol runs in both directions. The acoustic softapp and the OS Simulation put the CAD in a frame. The CAD also puts block editors in frames of its own.

## IFC is the second language of the drawing

Save Model writes `.ifc` and `.json` together (ROAD-3583). The Big Picture is filed as IFC (cad-6). A DXF carries the IFC model on a hidden layer (ROAD-3598).

## The drawing knows BIM parts

Blocks are placed from the library (ROAD-3577, ROAD-3603) and keep the part GlobalId (ROAD-3576). The drawing records the own ports of an occurrence (ROAD-3688). ROAD-3528 is cited for the CAD interpreting BIM parts in the Simulation.

## One vocabulary

Connectors and signal formats come from the contracts files, not from tables in this repository (ROAD-3588).

## Millimetres inside, any unit outside

Since cad-1 the store keeps millimetres. A unit switch moves nothing.

## From drawing to board

File, Export KiCad turns the sheet into a KiCad project, with the reference designators of the host.

## Wires with a destination

A wire can be a fly pair. A click on a fly capsule goes to the far end, also on another drawing (ROAD-3666).
