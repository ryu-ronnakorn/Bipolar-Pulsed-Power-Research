# Bipolar Pulsed Power Research

> My study notes, calculations and simulations on bipolar pulsed power generators: circuits that produce short, high-voltage pulses of both positive and negative polarity.

![Status](https://img.shields.io/badge/status-research%20%2F%20learning-blue)
![Domain](https://img.shields.io/badge/domain-power%20electronics-red)

> **Project status: Research / Learning.** This is a learning log, not a finished design. <!-- TODO: update as you progress -->

## 📌 Overview

Pulsed power concentrates energy over time: store it slowly, release it in a very short pulse. **Bipolar** pulses (alternating + and −) are used in applications such as pulsed electric field (PEF) processing, plasma/ozone generation and electroporation, where alternating polarity can reduce electrode effects and charge build-up.

<!-- TODO: say why you are studying this, e.g. senior project, lab, professor's research -->

## 🎯 Learning Objectives

- Understand basic pulse generator topologies and their trade-offs
- Simulate a bipolar pulse generator and study the effect of load and switch timing
- Learn semiconductor switch (MOSFET/IGBT) gate driving and isolation at high voltage
- Learn the safety practice for high-voltage, high-energy circuits

## 📖 Topics Covered

| Topic | Notes | Status |
|---|---|---|
| Capacitor energy storage & discharge | [`notes/01-energy-storage.md`](notes/) | _TODO_ |
| Full-bridge (H-bridge) bipolar pulse generation | [`notes/02-h-bridge.md`](notes/) | _TODO_ |
| Marx generator (solid-state) | [`notes/03-marx.md`](notes/) | _TODO_ |
| Gate driving & isolation | [`notes/04-gate-drive.md`](notes/) | _TODO_ |
| Load modelling (resistive / capacitive) | [`notes/05-load.md`](notes/) | _TODO_ |

## ⚙️ Example Topology: H-Bridge Bipolar Pulser

```mermaid
flowchart LR
    DC["HV DC supply"] --> C["Storage capacitor"]
    C --> HB["Full bridge<br/>S1–S4"]
    HB --> LOAD["Load"]
    CTRL["Controller<br/>pulse width · frequency · dead time"] --> GD["Isolated gate drivers"]
    GD --> HB
```

- **S1 + S4 on** → positive pulse across the load
- **S2 + S3 on** → negative pulse
- **Dead time** between them prevents shoot-through

## 🧪 Simulations

<!-- TODO: add your MATLAB/Simulink or LTspice files to simulation/ and screenshots to assets/ -->

| Simulation | Parameters | Result |
|---|---|---|
| H-bridge, resistive load | V = _?_, pulse width = _?_ µs, f = _?_ Hz | ![waveform](assets/hbridge-waveform.png) |

Tools: MATLAB/Simulink <!-- TODO: / LTspice / PSIM -->

## ⚠️ Safety

High-voltage pulsed circuits can be lethal even after power is removed, because charged capacitors hold energy. All work here is **simulation or low-voltage**. <!-- TODO: adjust if you work in a supervised lab -->

## 📚 References

<!-- TODO: list the real papers/books you read, e.g. -->
- H. Bluhm, *Pulsed Power Systems: Principles and Applications*, Springer
- <!-- TODO: IEEE papers on solid-state bipolar Marx / H-bridge pulse generators -->

## 📄 Project Status

`Research / Learning`
