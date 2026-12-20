# CircuitLab Pro

**Made by:** Irhaas Akmal

This is my electrical circuits project. I made a simple DC circuit simulator where I can draw a circuit and calculate its voltage and current.

## What it can do

- Draw wires and add resistors.
- Add voltage sources, current sources and ground.
- Change the value and name of a component.
- Rotate or reverse a component.
- Open and close a switch.
- Solve a circuit and see node voltages and branch currents.
- Save a circuit as a JSON file and open it again.
- Save the circuit drawing as a PNG image.

## How to open it

Open the live project here:

https://irhaas.github.io/LAB-TASK/

You can also download the repository and open `index.html` in a browser. It does not need any extra software to run.

## Circuits to check

Use the **Load example…** menu and then press **Solve**.

| Circuit | Expected answer |
|---|---|
| 12 V with two 1 kΩ resistors in series | 6 mA |
| 12 V, then 1 kΩ in series with two 1 kΩ parallel resistors | 8 mA total; 4 mA in each branch |
| Two sources with a 1 kΩ resistor connected from A to ground | A is about 8.33 V |
| Bridge circuit | Midpoint voltages are about 6.86 V and 5.14 V |

These are the expected values from the circuit calculations. I still need to check each example in the live simulator and compare the displayed answers.

## Things to test

1. Try solving a circuit without adding ground.
2. Leave one resistor end unconnected and press Solve.
3. Try a shorted voltage source.
4. Open the 12 V series example.
5. Change one 1 kΩ resistor to 2 kΩ. The current should change from 6 mA to 4 mA.
6. Try the series-parallel and bridge examples.

I have written the prompts and changes in [PROMPTS.md](PROMPTS.md).
