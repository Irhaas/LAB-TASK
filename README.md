# CircuitLab Pro

**Made by:** Irhaas Akmal

This is my electrical circuits project. It is a browser-based DC circuit editor and simulator for drawing circuits and calculating node voltages, branch currents and power.

## Features

- Draw wires and add resistors, voltage sources, current sources, switches and ground.
- Change component values and labels; rotate, reverse, delete and undo edits.
- Open and close switches while the simulation is running. The circuit is re-solved when a switch is toggled.
- See animated current dots: their direction follows the solved current, and their speed increases with current magnitude.
- See solved voltage and current labels beside components.
- View node voltages, branch voltage/current and a branch power table.
- Use **Check my answer** for a branch current, branch voltage or node voltage.
- Save a circuit as a JSON file, open a JSON file, and automatically restore the last circuit after reloading the same site in the same browser.
- Export the circuit drawing as a PNG image.

## How to open it

Open the live project here:

https://irhaas.github.io/LAB-TASK/

You can also download the repository and open `index.html` in a browser. It does not need any extra software to run.

## How to use

1. Select a tool and draw wires/components between grid points. Add a ground reference.
2. Click **Solve** to calculate the circuit.
3. Select a component to edit its label or value, rotate it, reverse it or delete it.
4. Select a switch and click it, or use **Toggle switch**, to open/close it. The circuit recalculates immediately.
5. Use **Check my answer** and enter a target in the prompt: `I:R1` for current in mA, `V:R1` for voltage across a component in V, or `N:2` for a node voltage in V.
6. Use **Download JSON** / **Open JSON** to keep a portable project file. Browser autosave also restores your latest circuit after a reload.

## Circuits to check

Use the **Load example…** menu and then press **Solve**.

| Circuit | Expected answer |
|---|---|
| 12 V with two 1 kΩ resistors in series | 6 mA |
| 12 V, then 1 kΩ in series with two 1 kΩ parallel resistors | 8 mA total; 4 mA in each branch |
| Two sources with a 1 kΩ resistor connected from A to ground | A is about 8.33 V |
| Bridge circuit | Midpoint voltages are about 6.86 V and 5.14 V |

For the switch test, place a switch in series with the 12 V, two 1 kΩ circuit: open should give 0 mA and closed should give 6 mA.

These are expected values from circuit calculations. Check the displayed answers against hand calculations before treating each example as verified.

## Verification status

The updated JavaScript passed syntax compilation and was exercised in a DOM-stub test harness. The 6 mA series case, 8 mA series-parallel case (4 mA in each branch), two-source node voltage (8.3333 V), bridge midpoint voltages (6.8571 V and 5.1429 V), and switch test (closed 6 mA / open 0 mA) matched the expected values. The harness also confirmed connecting-wire flows (6 mA in the series return wire and 4 mA along the series-parallel feed wires) and browser-local autosave restoration. A final hands-on check in a normal desktop/mobile browser is still recommended. The prompt/change log is in [PROMPTS.md](PROMPTS.md).
