# 01 – Design calculation: boost-converter pulse stage for a DBD ozone reactor

Source sheet: [`../calculations/boost_pulse_design.sm`](../calculations/boost_pulse_design.sm) (SMath Studio)

## Idea

One module of a pulsed-power ozone generator works like a boost converter with no output capacitor:

1. **Switch ON** for time `D/fs`. The inductor `L` charges from the low-voltage supply `Vdc` up to current `Io`.
2. **Switch OFF.** The inductor current dumps into the reactor capacitance and rings up as a damped LC resonance. The voltage across the reactor peaks at `Vpeak` and produces the discharge.

Running modules in opposite polarity gives a **bipolar** pulse train.

## Inputs

| Symbol | Value | Meaning |
|---|---|---|
| Vdc | 6 V | Input DC supply |
| C12 | 1 nF | Reactor (DBD cell) capacitance |
| Cg | 100 pF | Gap capacitance |
| Rg | 500 kΩ | Gap (discharge) resistance |
| fs | 30 kHz | Switching frequency |
| Vpeak | 750 V | Target peak voltage on the reactor |
| L | 16.28 µH | Boost inductor |
| D | 0.49 | Duty cycle |

## Equations and results

Total capacitance: `CT = C12 + Cg = 1.1 nF`

The switch-off transient is a series RLC with damping and ringing terms:

| Quantity | Formula | Result |
|---|---|---|
| Damping α | 1 / (2·Rg·CT) | 909 s⁻¹ |
| Ringing frequency β | ½·√(4/(L·CT) − (1/(Rg·CT))²) | 7.47 × 10⁶ rad/s |
| Time to peak tm | (1/β)·atan(β/α) | 210 ns |
| Required inductor current Io | (Vpeak − Vdc)·β·CT / (e^(−α·tm)·sin(β·tm)) | **6.12 A** |
| Pulse half-period tp | π/β | 420 ns |
| Inductor charge time tL | Io·L / Vdc | 16.6 µs |
| Switch on-time DT | D / fs | 16.3 µs |
| Inductor for the chosen β (check) | 4 / (CT·(4β² + (1/(Rg·CT))²)) | 16.28 µH ✔ |

## Sanity checks

- **On-time vs. charge time:** DT (16.3 µs) ≈ tL (16.6 µs), so with D = 0.49 at 30 kHz the inductor *just* reaches the required 6.1 A each cycle.
- **Energy balance:** ½·L·Io² = 0.305 mJ stored, and ½·CT·Vpeak² = 0.309 mJ needed on the reactor. These agree within about 1.5 %, so the numbers are self-consistent (damping is very light, since α ≪ β).
- **Power per module:** 0.305 mJ × 30 kHz ≈ **9.1 W**.

## What this tells me

- 6 V can reach 750 V pulses only because the energy is stored in `L` and released into a small capacitance in about 200 ns. The switch has to block around 750 V and carry 6 A peak.
- The pulse is very short (around 420 ns half-period). That suits ozone production, because it limits the time for arcs to form.

## Next steps

- [ ] Simulate one module in LTspice to confirm Io, Vpeak and the waveform
- [ ] Add switch and diode losses, and the inductor's ESR
- [ ] Two-module bipolar arrangement and its timing
