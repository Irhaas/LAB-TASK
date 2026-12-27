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
| 7 | Show moving current dots with the correct direction and a speed related to current, plus live V/I labels. | Animated dots follow solved current direction along components and connecting wires; larger current produces faster movement. Wire-loop paths whose ideal current division is ambiguous are not assigned a misleading animation. Component labels show their solved voltage and current. |
| 8 | Make the switch change between open and closed while the simulator is running. | Clicking a switch or using its Toggle button changes its state and re-solves immediately. Closed-switch current is calculated from KCL when it is uniquely determined; an ideal parallel-path case is shown as indeterminate. |
| 9 | Add one extra feature from the checklist. | The existing current-source tool, branch power table and PNG export are retained. A Check my answer button was added for branch current, branch voltage and node voltage. |
 
## Testing notes

- The updated inline JavaScript passed syntax compilation and ran in a DOM-stub test harness.
- The harness checked the 6 mA series circuit, the 8 mA series-parallel circuit (4 mA per parallel branch), the 8.3333 V two-source node, and the 6.8571 V / 5.1429 V bridge midpoint values. These matched the expected values.
- Wire-flow checks also showed 6 mA on the series return wire and 4 mA along the series-parallel feed wires. A constructed two-resistor series circuit gave 6 mA with its switch closed and 0 mA after opening the switch. Browser autosave restored and re-solved a saved example in the harness.
- A full manual check in a normal desktop/mobile browser is still recommended before treating every checklist item as fully verified.
- The branch current shown by the simulator is measured from terminal A to terminal B. A negative answer means the actual current flows from B to A.
- Browser autosave uses local storage in the same browser and site. The JSON export/import remains available for moving a circuit to another browser or computer.
