# Bipolar Pulsed-Power Ozone Generator – Research

> My study of high-voltage power supplies for ozone generation with dielectric-barrier-discharge (DBD) reactors, focused on **bipolar pulsed power built from modular boost converters**: literature review, design calculations and (next) simulation.

![Status](https://img.shields.io/badge/status-research%20%2F%20learning-blue)
![Domain](https://img.shields.io/badge/domain-power%20electronics-red)

> **Project status: Research / Learning.** Calculations are done; simulation and hardware are not yet started.

## 📌 Overview

Ozone (O₃) is a strong disinfectant for air and surfaces. It is produced by driving a **DBD reactor** (two electrodes separated by a dielectric and a gas gap) with high-voltage, high-frequency or pulsed excitation. The power supply largely decides the efficiency, so most research focuses on the converter topology.

This repo collects what I learn about:

- **Full-bridge resonant / phase-shifted PWM inverters** feeding DBD loads (the classic approach)
- **Bipolar pulsed power from modular boost converters** (the approach I am studying in depth): a low-voltage DC supply charges an inductor, and on switch-off the energy rings into the reactor's capacitance to make a short, high-voltage pulse. Alternating polarity gives a bipolar pulse train.

## 🎯 Learning Objectives

- Model the DBD reactor electrically (Cdielectric, Cgap, Rgap)
- Size the boost inductor, duty cycle and switching frequency for a target peak voltage
- Compare pulsed vs. resonant-inverter supplies
- Simulate a module, then a bipolar pair
- Learn the safety practice for high-voltage, high-energy circuits

## 🧮 Design Calculation (done)

Full working: [`notes/01-boost-pulse-design.md`](notes/01-boost-pulse-design.md) · SMath sheet: [`calculations/boost_pulse_design.sm`](calculations/boost_pulse_design.sm)

| Input | Value | | Result | Value |
|---|---|---|---|---|
| Vdc | 6 V | | Required inductor current Io | **6.12 A** |
| Reactor C12 + Cg | 1 nF + 100 pF | | Time to voltage peak | 210 ns |
| Gap Rg | 500 kΩ | | Pulse half-period | 420 ns |
| fs / D | 30 kHz / 0.49 | | Inductor charge time vs. on-time | 16.6 µs vs. 16.3 µs |
| Target Vpeak | 750 V | | Boost inductor L | 16.28 µH |
| | | | Energy per pulse / power per module | 0.305 mJ / ≈ 9.1 W |

Energy check: ½LIo² (0.305 mJ) ≈ ½CT·Vpeak² (0.309 mJ), within about 1.5 %.

## ⚙️ Topology Under Study

```mermaid
flowchart LR
    DC["Low-voltage DC<br/>(6 V)"] --> L1["Boost L"] --> SW1["Switch +"]
    DC --> L2["Boost L"] --> SW2["Switch −"]
    SW1 -->|"+ pulse"| R["DBD reactor<br/>C12 · Cg · Rg"]
    SW2 -->|"− pulse"| R
    CTRL["Gate timing<br/>fs, D, phase"] --> SW1
    CTRL --> SW2
```

## 📖 Topics

| Topic | Notes | Status |
|---|---|---|
| Boost-converter pulse stage sizing | [`notes/01-boost-pulse-design.md`](notes/01-boost-pulse-design.md) | ✅ done |
| DBD reactor equivalent circuit | _TODO_ | 📖 reading |
| Phase-shifted PWM full-bridge inverter for ozone | _TODO_ | 📖 reading |
| LTspice simulation of one module | _TODO_ | ⏳ next |
| Bipolar two-module timing | _TODO_ | ⏳ planned |

## ⚠️ Safety

Pulsed high-voltage circuits can be lethal, and capacitors stay charged after power is removed. Ozone is also toxic to breathe at elevated concentrations. All work here is calculation and simulation. Any hardware will only be built under lab supervision.

## 📚 References (papers studied)

- *Development of a Bipolar Pulsed-Power Ozone Generator Based on Modular Boost Converters for Air Sanitization*
- *Development of a High-Frequency Power Source Dedicated to DBD Reactors for Ozone Production*
- *Analysis and Modelling of an Ozone Generator Using a Phase-Shift PWM Full-Bridge Inverter*
- *Circuit Analysis and Modeling of a Phase-Shifted Pulsewidth Modulation Full-Bridge-Inverter-Fed Ozone Generator*
- *High-Voltage High-Frequency Power Supply Using a Phase-Shifted PWM Full-Bridge Inverter Fed Ozone Generator*
- *Low-Power High-Voltage High-Frequency Power Supply for Ozone Generation*
- *Soft-Switched Technology for Ozone Generator Based on Capacitive Phase Shift Control*
- *A Current-Fed Asymmetric LLCC Resonant Converter for DBD Applications*
- *Analysis and Assessment of Use of Voltage and Current Inverters Applied to the Ozone Generation in High Frequency*
- *Analysis and Design of Full-Bridge Resonant Inverter for High-Frequency AC Distributed Power System Application*
- *Standardization of Gaseous Ozone Disinfectant Efficacy: Recommendations of Methods and Conditions for Future Comparative Studies*

<!-- TODO: add authors / journal / year / DOI for each paper -->

## 📄 Project Status

`Research / Learning`
