# CircuitLab Pro

**Author:** Irhaas Akmal

CircuitLab Pro is a browser-based DC circuit editor and simulator. It lets you draw a circuit on a grid, edit component values, set a ground reference, and solve the circuit using modified nodal analysis (MNA).

## Features

- Grid-based wire and component placement
- Resistors, independent voltage sources, independent current sources, switches, and ground
- Component labels, value editing, rotation, and source reversal
- Undo, clear, and selectable example circuits
- Node-voltage and branch-current results
- JSON project export/import and PNG schematic export
- Clear solver messages for missing ground, shorted voltage sources, and singular/disconnected circuits

## Run the project

Open the live GitHub Pages site:

https://irhaas.github.io/LAB-TASK/

Or download/clone the repository and open `index.html` in a modern browser. No build step or external library is required.

## Week 1 review checks

| Circuit | Expected result |
|---|---|
| 12 V with two 1 kΩ series resistors | 6 mA |
| 12 V → 1 kΩ → (1 kΩ ∥ 1 kΩ) | 8 mA total; 4 mA in each parallel branch; 4 V across the parallel pair |
| Two sources: 10 V through 1 kΩ and 15 V through 1 kΩ into node A, with 1 kΩ from A to ground | A = 8.33 V; source branch currents = 1.67 mA and 6.67 mA |
| Bridge: 12 V supply; left 1 kΩ/2 kΩ, right 2 kΩ/1 kΩ, and 1 kΩ bridge resistor | Midpoint voltages = 6.86 V and 5.14 V; bridge current = 1.71 mA; total supply current = 8.57 mA |

Use the **Load example…** menu to load the matching test circuit, then press **Solve**. These are expected analytical values; confirm the rendered results in the browser before marking a check as complete.

## Error checks

- Missing ground: solver should show a clear error.
- Unconnected resistor terminal: solver should report a singular/disconnected circuit rather than display NaN.
- Shorted non-zero ideal voltage source: solver should report a short-circuit error.
- Edit/delete: change a 1 kΩ resistor in the 6 mA series example to 2 kΩ; the current should become 4 mA.

## Development notes

See [PROMPTS.md](PROMPTS.md) for the prompt log and outcomes. Update it when new prompts are used and test results change.
