# Lathe G-code generator

A conversational programmer for a CNC lathe with an SZGH CNC990TDb control (front tool post, Fanuc-compatible G-codes). Pick operations, enter dimensions, and get G-code straight away, with a 2D preview of the workpiece and toolpaths and a move-by-move simulation.

Everything is one self-contained file: `index.html`. Open it in a browser, no build step.

## Operations

- Bar feed (M00): tool as bar stop, feed the bar by hand
- Facing (G94)
- Profile turning (G71 / G70), with chamfers and radii, points draggable in the drawing
- Ball turning on a stem (G73 / G70), with neck radius and a tool reach check
- Drilling (G74), optional mouth chamfer with a separate chamfer tool, cut in several 45° passes
- Boring (G71 / G70 ID)
- O.D. grooving (G75), I.D. grooving (G75 ID), face grooving (G74), each with optional 45° edge chamfers cut by the grooving insert in several passes
- O.D. and I.D. threading (G76)

## Conventions

- Dimensions in mm, X as diameter, feed per revolution (G99)
- Nose radius compensation as the CNC990TDb with a front tool post needs it: G41 for O.D. finishing, G42 for I.D. (mirrored compared with a rear-turret Fanuc); arcs G2/G3 as standard
- G96 constant surface speed with a G50 limit, or G97 constant spindle speed per operation
- Before every tool change the tool retracts in Z in front of the work, then in X outside the largest diameter; the spindle stops (M05), X goes home (G28 U0.) and Z moves to the tool change position Z20 (fixed, because G28 W0. would go towards the chuck); each operation ends with M01

The drawing and simulation show the tool on the operator side (front tool post) by default; 'tool at front' switches to the rear view.

Jobs can be saved and opened as `.json` files, and the G-code can be copied or downloaded (straight into a chosen folder in Chrome or Edge).

Cutting data are starting values for carbide tools. Always check generated code in a simulation or with a dry run, and match the zero point, tool positions and G28 use to your own machine.

## Use it

A link to [Lathe G-code generator](https://sendie61.github.io/Lathe-G-code-generator/)
