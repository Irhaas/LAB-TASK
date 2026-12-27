# PROMPTS.md

This file records the prompts and changes used while building the circuit simulator, including whether each change was added and what still needs hands-on verification.

| No. | What I asked for | What happened |
|---|---|---|
| 1 | Make a DC circuit simulator with a grid, wires, resistors and sources. | The main circuit editor was made and can be opened in the browser. |
| 2 | Fix placing wires and components on the grid. | Components and wires can be placed by dragging between grid points. |
| 3 | Add a solver to calculate node voltages and branch currents. | Modified nodal analysis (MNA) was added. The 12 V circuit with two 1 kΩ resistors is expected to give 6 mA. |
| 4 | Add editing options, rotation, reverse, undo and save/load. | Rotate, reverse, delete and undo are available. JSON download/open is available, and the browser now autosaves and restores the circuit on reload. |
| 5 | Use short names like R1 and V1 and show clearer errors. | Short component names and error messages are included. |
| 6 | Add the circuits from the teacher's next checklist. | Series-parallel, two-source and bridge examples are available in the example menu. Their results still need manual comparison against the hand calculations. |
| 7 | Show moving current dots with the correct direction and a speed related to current, plus live V/I labels. | Animated dots follow the solved branch-current direction; larger current produces faster movement. Component labels show their solved voltage and current. |
| 8 | Make the switch change between open and closed while the simulator is running. | Clicking a switch or using its Toggle button changes its state and re-solves immediately. Closed-switch current is calculated from KCL when it is uniquely determined; an ideal parallel-path case is shown as indeterminate. |
| 9 | Add one extra feature from the checklist. | The existing current-source tool, branch power table and PNG export are retained. A Check my answer button was added for branch current, branch voltage and node voltage. |
 
## Testing notes

- The updated inline JavaScript passed a syntax compilation check.
- A browser-based interaction test and a manual comparison of every example circuit have not yet been completed. Do those before treating every checklist case as fully verified.
- The branch current shown by the simulator is measured from terminal A to terminal B. A negative answer means the actual current flows from B to A.
- Browser autosave uses local storage in the same browser and site. The JSON export/import remains available for moving a circuit to another browser or computer.
