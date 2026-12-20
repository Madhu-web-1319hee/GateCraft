# GateCraft

GateCraft – Digital Logic Simulator

Project Overview

GateCraft is a browser-based digital logic simulator built using HTML, CSS and JavaScript. It allows users to create digital circuits, connect logic gates and observe their output values.

Live Demo

https://madhu-web-1319hee.github.io/GateCraft/

GitHub Repository
https://github.com/Madhu-web-1319hee/GateCraft/blob/main/index.html

Features

- AND, OR, NOT and XOR logic gates.
- Toggle input switches.
- LED output indicators.
- Visual wire connections between components.
- HIGH (1) and LOW (0) output display.
- Play, Pause and Single Step simulation controls.
- Adjustable simulation speed.
- JSON circuit save and load.
- Automatic local storage saving.
- SR latch preset.

Technologies Used

- HTML5
- CSS3
- JavaScript
- SVG
- Browser Local Storage

How to Use

1. Open the live demo.
2. Add input switches and logic gates.
3. Click an OUT pin and then an IN pin to connect components.
4. Change input values.
5. Observe the output of the logic gates.
6. Use simulation controls to run or pause the circuit.
7. Save and load circuits using JSON.

Technical Implementation

1. How are circuit connections represented?

Each connection is stored as an object containing the source component ID, destination component ID and destination input index. SVG paths visually represent these connections.

2. How does the simulator handle feedback?

The simulator uses repeated evaluation passes with a fixed maximum number of iterations. This prevents an infinite evaluation loop when feedback connections are present.

Developer

Madhu

Project: Script Wars 2026 – GateCraft
