---
title: "Designing an Amplifier from Scratch"
date: 2026-11-11T16:21:07Z
draft: false
summary: "An LTspice case study on transistor biasing, output drive, and feedback across two amplifier designs."
description: "An Electronics II project that progressed from an all-BJT voltage amplifier to a MOSFET–BJT audio amplifier with global feedback."
tags: ["Electronics", "Analog Design", "LTspice"]
showTableOfContents: true
alt: "Close-up of a green circuit board with discrete components and integrated circuits"
---
{{< katex >}}

For my Electronics II project, I designed and simulated two discrete transistor amplifiers in LTspice. The first was an all-BJT design optimized for open-loop gain and low quiescent power. The second needed to drive a load one tenth the size, so I redesigned it around a MOSFET input stage, a Class AB BJT output stage, and global negative feedback. Both designs used ±10 V supplies and had a 200-unit component budget set by the assignment.

## Phase 1 — An all-BJT voltage amplifier

The first design had to deliver more than 54 dB of differential gain, more than 80 dB of common-mode rejection, and at least 6 V peak-to-peak into 500 Ω. Quiescent power had to stay below 60 mW, and the assignment ruled out a push-pull output stage.

### Trading voltage gain for input resistance

I chose a BJT differential input pair for its transconductance at low bias current. At roughly 147 μA per transistor, the pair's estimated input resistance was 68 kΩ, with limited margin above the 50 kΩ requirement. Adding 200 Ω of emitter degeneration per transistor increased the estimate to 150 kΩ.

$$
R_{\mathrm{in,diff}} \approx 2\bigl(r_\pi + (\beta + 1)R_E\bigr)
$$

Degeneration reduced the first stage's effective transconductance. I used a cascode to limit the Miller effect in the input pair and a second differential stage with a PNP current-mirror load to recover voltage gain. The two stages also used separate tail current sources to improve common-mode rejection.

### Shifting the output bias to get more swing

A 6 V peak-to-peak signal centered at ground requires 6 mA of peak load current in either direction. A single-ended emitter follower biased to supply 6 mA continuously would consume about 120 mW across the 20 V rail span, twice the quiescent power budget for the entire circuit.

I added a level shifter ahead of two cascaded PNP emitter followers and set the output bias near −3.3 V. The output transistor could sink current on the negative side of the swing, while the 616 μA bias source limited the positive output to about +0.3 V under load. This yielded a simulated 6.7 V peak-to-peak swing with a negative DC offset.

| Metric | LTspice result |
| --- | ---: |
| Differential voltage gain | 103 dB |
| Common-mode rejection ratio | 89 dB |
| Differential input resistance | 150 kΩ |
| Output resistance | 3 Ω |
| Output swing into 500 Ω | 6.7 V peak-to-peak |
| Quiescent power | 47.4 mW |
| Component cost | 180 units |

The high-impedance gain node limited bandwidth. Simulated gain began to roll off beyond about 10 kHz.

## Phase 2 — Driving a 50 Ω load

The second design needed at least 16 V peak-to-peak into 50 Ω, which requires the output stage to source and sink 160 mA at the peaks. The assignment also called for a closed-loop voltage gain of 18–22 V/V and a differential input resistance above 1 MΩ. The first design already used 180 of the 200 available component units, leaving too little room for the new output stage and feedback network.

### A MOSFET front end and a Class AB BJT output

I used a cascoded NMOS differential pair with a PMOS current-mirror load to meet the input resistance requirement in simulation. A local DC feedback loop set the input pair's bias at about 162 μA per branch. A PMOS common-source stage supplied the second stage of voltage gain.

For the output, I used complementary BJT emitter followers to fit the required load current within the available voltage headroom. Two diode-connected transistors biased the pair into Class AB to reduce crossover distortion. The complete design cost 172 units using the assignment's component weights.

### Setting AC gain and DC offset with feedback

I fed the output back to the inverting input through a 200 kΩ resistor. A 10 kΩ resistor in series with a 10 μF capacitor connected the inverting input to the negative supply rail. At the 1 kHz test frequency, the capacitor's impedance was small relative to 10 kΩ, giving a nominal non-inverting gain of 21 V/V.

$$
A_{v,\mathrm{closed}} \approx 1 + \frac{200\,\mathrm{k}\Omega}{10\,\mathrm{k}\Omega}
= 21\,\mathrm{V/V}
$$

At DC, the capacitor opens the shunt leg and the circuit operates with unity feedback. The simulated output offset was 223 μV with the input held at 0 V.

| Metric | LTspice result |
| --- | ---: |
| Closed-loop voltage gain | 20.92 V/V |
| Output swing into 50 Ω | 17 V peak-to-peak |
| Total harmonic distortion at 1 kHz and 50 mV input | 0.064% |
| THD with injected bias noise | 0.065% |
| Closed-loop output resistance | 128 mΩ |
| Quiescent power | 337 mW |
| Component cost | 172 units |

I also ran a transient simulation with a WAV input to check how the amplifier handled an audio signal.

## What I would revisit

The second design drew 337 mW at quiescence against a 190 mW target. One bias reference branch alone drew 5.75 mA across the 20 V rail span, accounting for about 115 mW. I would reduce the current in that branch and recheck the operating points, output swing, and distortion.

Supply rejection was another weak point. The cascode bias came from a divider across the supply rails, giving ripple a path into the signal stages. I would try a supply-insensitive bias reference and measure supply-to-output coupling across frequency.

The project notes give an output-stage efficiency of 69%, calculated from 804 mW delivered to the load and 1.163 W drawn by the output stage. A 17 V peak-to-peak sine wave across 50 Ω corresponds to about 723 mW. I would measure output power and supply power over the same steady-state cycles to resolve the discrepancy.
