# PROMPTS.md

A record of the AI prompts used while developing CircuitLab Pro.

> These are concise summaries of the prompts from the project conversation, not guaranteed verbatim transcripts.

| # | Prompt summary | Result |
|---|---|---|
| 1 | Build a browser-based DC circuit simulator with a grid, component tools, editing, saving, and a solver. | Worked as the initial project; the live page and drawing tools were available. |
| 2 | Fix the circuit editor so wires and components can be placed and connected on grid points. | Partly worked; the editor supports placing wires and components. |
| 3 | Add circuit solving using nodal analysis / modified nodal analysis and show node voltages and branch currents. | Worked for the checked 12 V circuit with two 1 kΩ series resistors: 6 mA. |
| 4 | Add component editing, rotation, source reversal, undo, example circuits, and JSON/PNG export. | Implemented; these controls are present in the project. |
| 5 | Improve component labels and show clearer errors for missing ground or disconnected circuits. | Implemented; short labels and clearer validation are included. |
| 6 | Add the teacher's Week 1 review examples: series-parallel, two-source, and bridge circuits; check expected values and document the work. | Implemented in this update as selectable presets. The expected values are recorded in README.md; please also verify each preset in the live browser before submission. |

## How to use this log

- Add a new row whenever a new prompt is used.
- Record whether the change worked, partly worked, or needs more testing.
- Keep the prompt summary honest; do not mark a feature as tested unless it was actually tested.
