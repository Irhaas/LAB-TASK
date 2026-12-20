# PROMPTS.md

This file is my record of the instructions I used while working on the circuit simulator and what happened after each change.

| No. | What I asked for | What happened |
|---|---|---|
| 1 | Make a DC circuit simulator with a grid, wires, resistors and sources. | The main circuit editor was made and can be opened in the browser. |
| 2 | Fix placing wires and components on the grid. | Components and wires can be placed by dragging between grid points. |
| 3 | Add a solver to calculate node voltages and branch currents. | The solver was added. I checked the 12 V circuit with two 1 kΩ resistors and got 6 mA, which matched my hand calculation. |
| 4 | Add editing options, rotation, reverse, undo and save/load. | These options are available in the project. |
| 5 | Use short names like R1 and V1 and show clearer errors. | Short component names and error messages were added. |
| 6 | Add the circuits from the teacher's next checklist. | Series-parallel, two-source and bridge examples were added to the example menu. I still need to test their displayed results. |

## Testing notes

I should not mark a circuit as working until I have opened it, pressed Solve and checked the answer myself.

The branch current shown by the simulator is measured from terminal A to terminal B. A negative answer means the current is flowing the other way.
