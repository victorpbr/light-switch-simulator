# Light Switch Simulator

A single-page web app for sketching a rough floor plan, placing lights, wall boxes and switch modules, wiring them, and flipping switches to see which lights turn on.

Built to model existing home wiring (Brazilian-style 4×2 and 4×4 wall boxes) and to try alternative layouts before touching any wires.

## Features

- **Blueprint:** draw walls and room labels, optionally over a photo of your floor plan.
- **Wall boxes:** 4×2 (3 modules) and 4×4 (6 modules) boxes with 1-way (*simples*), 3-way (*paralelo*) and 4-way (*intermediário*) modules. Drag modules between slots and the wires follow.
- **Loads:** mains lamps, LEDs that need a driver, and LED drivers (the AC side is marked).
- **Wiring:** drag from one terminal to another. Any terminal can also be marked as fed straight from live (*fase*).
- **Simulation:** flip switches and watch live wires turn red, the DC side of powered drivers turn blue, and lights glow. You get a warning when an LED is on mains without a driver.
- **Circuit colours:** each return wire (*retorno*) gets its own colour, and the two wires between a pair of switches share a colour.
- **Tidy routing:** wires are routed on a grid around objects and hop where they cross.
- **Switch combinations table:** for every circuit, which switches control which lights.
- **Scenarios:** duplicate a layout to compare alternatives. Export and import as JSON.

Neutral is assumed to reach every light and driver, so only the live path is simulated.

## Usage

Open `index.html` in a browser. There is no build step and nothing to install.

Your work is saved in the browser's local storage. Use **Export** to keep a copy.

To load the example, click **Import**, then **Open .json file**, and pick `examples/example-house.json`.

## Shortcuts

| Key | Tool |
| --- | --- |
| V | Select & wire |
| S | Flip switches |
| W | Wall |
| T | Label |
| 2 / 4 | Box 4×2 / 4×4 |
| L / E / D | Lamp / LED / LED driver |
| P / J | Live feed / Junction |
| Ctrl+Z / Ctrl+Shift+Z | Undo / Redo |
| Delete | Delete selection |

## Disclaimer

This is a planning aid, not an electrical design tool. Turn off the breaker before working on wiring, and follow local code (in Brazil, NBR 5410), or hire a qualified electrician.
