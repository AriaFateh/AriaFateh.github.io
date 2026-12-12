---
title: "Designing an Amplifier from Scratch: Two Phases of Trade-offs, Biasing Headaches, and Feedback"
date: 2026-11-11
draft: false
summary: "A look into my Electronics II project—moving from an all-BJT high-gain amplifier in Phase 1 to a hybrid MOSFET-BJT audio power amplifier with global negative feedback in Phase 2."
tags: ["Electronics", "Analog Design", "LTspice", "Amplifiers", "Hardware"]
---

For my Electronics II course project, the goal was simple on paper: design a multi-stage transistor amplifier from scratch in LTspice to meet a strict list of specifications. In practice, it turned into a balancing act between gain, DC operating points, voltage swing, power consumption, and an arbitrary "component budget" where every single part had a price tag (MOSFETs cost $3$ units, BJTs cost $5$, resistors cost $10$, and capacitors cost a painful $40$ units, with a hard cap of $200$ units total).

The project was split into two phases. Phase 1 was all about raw open-loop voltage gain and signal conditioning under tight quiescent power limits, while Phase 2 forced the amplifier to drive a heavy $50\ \Omega$ load with high efficiency, low distortion, and global negative feedback—ultimately testing it with an actual `.wav` audio file.

Here is how the design evolved, why I made the choices I did, and why I ended up throwing away my entire Phase 1 circuit when Phase 2 started.

---

## Phase 1: The All-BJT Approach (and the "No Push-Pull" Catch)

In the first phase, we had to work with $\pm 10\text{ V}$ supplies and drive a $500\ \Omega$ load while hitting these targets:
* **Differential Gain ($A_{vd}$):** $> 54\text{ dB}$ ($\sim 500\text{ V/V}$)
* **CMRR:** $> 80\text{ dB}$
* **Output Swing:** $\ge 6\text{ V}_{pp}$ without clipping
* **Input Resistance ($R_{in}$):** $> 50\text{ k}\Omega$
* **Output Resistance ($R_{out}$):** $< 5\text{ k}\Omega$
* **Quiescent Power ($P_Q$):** $< 60\text{ mW}$ (no load)
* **The Catch:** We were **not allowed** to use a Push-Pull output stage.

*[Insert Phase 1 Full Schematic here]*

### Why 100% BJT?
When you need high voltage gain while keeping quiescent power under $60\text{ mW}$ on a $\pm 10\text{ V}$ supply, your total current budget across the entire chip is only $3\text{ mA}$. BJTs give you way more transconductance ($g_m = \frac{I_C}{V_T}$) per microamp of bias current than MOSFETs do. So, for Phase 1, I went with a pure BJT architecture: $20$ BJTs and $8$ resistors, landing at a total cost of $180$ out of $200$.

### Stage 1 & Stage 2: Trading Gain for Input Impedance
A standard BJT differential pair has an input resistance of $2r_\pi$. With my input pair ($Q_7, Q_9$) biased at around $147\ \mu\text{A}$ per branch, $r_\pi$ was roughly $34.4\text{ k}\Omega$. That would give a differential input resistance of about $68\text{ k}\Omega$—technically above the $50\text{ k}\Omega$ minimum, but way too close for comfort.

To fix this, I added $200\ \Omega$ emitter degeneration resistors ($R_2$ and $R_{10}$). Looking into the base, the resistance gets multiplied by $\beta + 1$:

$$R_{in,diff} = 2 \left( r_\pi + (\beta + 1)R_e \right) \approx 150\text{ k}\Omega$$

That solved the input resistance problem, but emitter degeneration kills your transconductance, dropping the effective $G_{m1}$ down to $2.69\text{ mA/V}$ and limiting the first stage's differential gain to about $43\text{ V/V}$. On top of the input pair, I stacked $Q_6$ and $Q_8$ as a **cascode stage** (biased at a fixed DC voltage $V_B$ from the reference divider) to shield the input pair from the Miller effect and keep the output impedance of the first stage high before hitting the $50\text{ k}\Omega$ load resistors ($R_5, R_6$).

Because Stage 1 only gave me a gain of $43\text{ V/V}$, I cascaded it into a **second differential pair** ($Q_4, Q_5$) loaded with a PNP active current mirror ($Q_{13}, Q_{14}$). This did two huge things for the circuit:
1. **Massive Gain:** With the active load providing a high output resistance ($R_{out2} \approx 220\text{ k}\Omega$), the second stage delivered a voltage gain of nearly $1950\text{ V/V}$, pushing the total simulated differential gain to $103\text{ dB}$ ($140 \times 10^3\text{ V/V}$)—crushing the $54\text{ dB}$ requirement.
2. **Crushing the Common-Mode Signal:** Cascading two differential stages, each with its own tail current source ($Q_{10}$ and $Q_{26}$), meant the common-mode signal got attenuated twice ($A_{c1} \approx -0.11$, and the active-load stage $A_{c2} \approx -2.6 \times 10^{-4}$). That gave a simulated $\text{CMRR}$ of $89\text{ dB}$.

*[Insert Phase 1 AC Gain / CMRR Plots here]*

### Level Shifting and the Output Swing Workaround
The hardest part of Phase 1 wasn't the gain; it was getting a $6\text{ V}_{pp}$ swing across a $500\ \Omega$ load *without* a push-pull stage while burning less than $60\text{ mW}$ at rest.

Think about what happens in a normal Class A emitter follower driving $500\ \Omega$ centered at $0\text{ V}$: to swing $+3\text{ V}$ and $-3\text{ V}$, your current source has to supply at least $6\text{ mA}$ of standing bias current. On a $20\text{ V}$ rail-to-rail supply ($\pm 10\text{ V}$), $6\text{ mA}$ in the output stage alone burns $120\text{ mW}$—double our entire $60\text{ mW}$ power budget!

So I had to get creative with the DC level shifting and the output buffer:
* First, coming out of the high-impedance node at $Q_5$'s collector, I couldn't connect the $500\ \Omega$ load directly without destroying the voltage gain. I inserted an intermediate buffer/level-shifter ($Q_{11}$ PNP driving $Q_{15}$ NPN with $R_7 = 25\text{ k}\Omega$ biased by current source $Q_{12}$). By running a controlled bias current through $R_7$, I could shift the DC voltage down to whatever baseline I needed.
* Second, for the output buffer, I used two cascaded PNP emitter followers ($Q_{18}$ driving the output transistor $Q_1$, biased by the top PNP current source $Q_2$ at $\sim 616\ \mu\text{A}$). Why cascade two PNPs? Because the output impedance gets divided by $\beta^2$:

$$R_{out} \approx \frac{R_{bias}}{\beta^2} \approx 3\ \Omega$$

Now, how did a PNP follower with a $616\ \mu\text{A}$ current source swing $6.7\text{ V}_{pp}$ across $500\ \Omega$? **By shifting the DC operating point into the negative region.** 

Because $Q_1$ is a PNP emitter follower, its emitter can *sink* as much current as needed into $V_{EE}$ when pulling the output negative (all the way down to $-8.6\text{ V}$), whereas its positive swing is capped when the $616\ \mu\text{A}$ current from $Q_2$ gets completely diverted into the $500\ \Omega$ load ($V_{max} = I_{C2} \times 500\ \Omega \approx +0.3\text{ V}$). By biasing the resting DC output around $-3.3\text{ V}$, the entire $6.7\text{ V}_{pp}$ sine wave lived comfortably in the negative voltage range where $Q_1$ had plenty of drive strength.

*[Insert Phase 1 Transient Swing Plot here]*

With that workaround, Phase 1 passed every single requirement: $A_{vd} = 103\text{ dB}$, $R_{in} = 150\text{ k}\Omega$, $R_{out} = 3\ \Omega$, Swing $= 6.7\text{ V}_{pp}$, $P_Q = 47.4\text{ mW}$, and Cost $= 180$. The only real weakness was frequency response—because of the massive open-loop impedance at the active load node, the gain started rolling off past $10\text{ kHz}$.

---

## Phase 2: Driving $50\ \Omega$, Global Feedback, and Starting Over

Then came Phase 2. The load resistance dropped by a factor of ten (down to $R_L = 50\ \Omega$), and the new spec sheet looked like an actual audio power amplifier:
* **Closed-Loop Gain ($A_{v,closed}$):** $18$ to $22\text{ V/V}$ (using a two-resistor feedback network)
* **Output Swing:** $\ge 16\text{ V}_{pp}$ on $50\ \Omega$ without clipping
* **Output Stage Efficiency ($\eta_{out}$):** $> 60\%$ at $16\text{ V}_{pp}$
* **THD:** $< 0.08\%$ (normal) and $< 1\%$ (with noisy bias supplies)
* **Differential Input Resistance:** $> 1\text{ M}\Omega$
* **Output Resistance:** $< 50\ \Omega$
* **Cost:** $\le 200$ units

### Why I Scrapped the Phase 1 Circuit
At first, I tried to take my Phase 1 circuit, slap a Class AB push-pull stage onto the end, and wrap a feedback loop around it. It fell apart immediately for three reasons:
1. **The Budget:** My Phase 1 core already cost $180$ units. Adding a proper Class AB output stage, its bias mirror, and a feedback network (which needed a $40$-unit capacitor) pushed the cost way over $200$.
2. **Input Impedance:** The new spec demanded $R_{in,diff} > 1\text{ M}\Omega$. Doing that with BJTs requires starving the input stage of current or using huge degeneration resistors.
3. **Power:** A $20$-BJT front-end plus a high-current output stage was simply burning too much power.

So I started with a clean schematic and designed a **hybrid MOSFET + BJT architecture**: MOSFETs for the voltage amplification and biasing front-end, and BJTs strictly for the high-current Class AB output stage. Since MOSFETs only cost $3$ units (versus $5$ for BJTs), the final Phase 2 circuit ($14$ MOSFETs, $8$ BJTs, $5$ resistors, $1$ capacitor) came in at $172$ units.

*[Insert Phase 2 Full Schematic here]*

### The MOSFET Front-End and Self-Stabilizing Bias Loop
Switching the input pair ($M_3, M_4$) to NMOS transistors solved the $1\text{ M}\Omega$ input resistance requirement instantly—gate current is zero, so $R_{in,diff} = \infty$. Just like in Phase 1, I cascoded the input pair with $M_6$ and $M_7$ (biased at $V_b = 8.18\text{ V}$ via the $R_1, R_2$ voltage divider) and loaded it with a PMOS current mirror ($M_8, M_9$).

If you look closely at the bottom of the input stage on the schematic, the tail current source is actually two NMOS transistors stacked in series ($M_{13}$ on top of $M_{16}$), tied into a feedback loop with $M_1$ and $M_2$:
* The reference branch on the far left ($M_5$ and $M_{12}$) carries a fairly large current ($\sim 5.75\text{ mA}$). If $M_{16}$ simply mirrored $M_{12}$ in saturation, it would pull nearly $6\text{ mA}$ through the input differential pair.
* Instead, because $M_{13}$ sits above it and limits the current, $M_{16}$ gets pushed deep into the **triode (linear) region** ($V_{S13} \approx -9.98\text{ V}$, so $V_{DS16}$ is only $\sim 20\text{ mV}$), acting like a degeneration resistor.
* Meanwhile, the drain of $M_6$ drives the gate of PMOS $M_2$, which feeds the diode-connected NMOS $M_1$, which in turn biases the gates of $M_{13}$ (the tail source) and $M_{14}$ (the second-stage current source). This creates a self-stabilizing DC bias loop that locks the operating current of the input pair to right around $162\ \mu\text{A}$ per branch.

From the single-ended output of the first stage (drain of $M_7$/$M_9$), the signal drives the gate of a PMOS common-source stage ($M_{15}$) loaded by the NMOS current source $M_{14}$ ($\sim 430\ \mu\text{A}$). This gives us a high-gain second stage whose output can swing freely between the rails.

### Why BJTs for the Class AB Output Stage?
While MOSFETs were great for the front-end, using them to drive a $50\ \Omega$ load to $16\text{ V}_{pp}$ ($\pm 8\text{ V}$) is rough. At $\pm 8\text{ V}$ across $50\ \Omega$, the output stage has to source and sink $160\text{ mA}$ of peak current. With standard MOSFETs, pulling $160\text{ mA}$ requires a huge gate-to-source overdrive voltage ($V_{GS}$), which eats into your voltage headroom and causes early clipping on a $\pm 10\text{ V}$ supply.

BJTs ($Q_1$ NPN and $Q_2$ PNP) keep their $V_{BE}$ drop around $0.7\text{--}0.8\text{ V}$ even at high currents. Because the MOSFET front-end couldn't supply the base current needed to bias the BJT output stage directly, I built a dedicated BJT bias network ($Q_5, Q_6$ with $R_3 = 15\text{ k}\Omega$ setting a $1.24\text{ mA}$ reference current, mirrored by $Q_8$ at the top and $Q_7$ at the bottom). Between the bases of $Q_1$ and $Q_2$, two diode-connected NPNs ($Q_3, Q_4$) act as a level shifter to bias the output pair right at the edge of conduction ($I_{E1,2} \approx 1.45\text{ mA}$), completely eliminating the Class B crossover dead-zone.

*[Insert Phase 2 Output Stage Schematic here]*

With this Class AB stage, the amplifier easily hit $17\text{ V}_{pp}$ of clean swing across $50\ \Omega$, delivering $804\text{ mW}$ to the load while the output stage consumed $1.163\text{ W}$—giving an output stage efficiency of:

$$\eta_{out} = \frac{P_{R_L}}{P_{out\text{-}stage}} \times 100\% = 69\%$$

*(And as a quick experiment for the bonus section, dropping $R_3$ from $15\text{ k}\Omega$ to $12\text{ k}\Omega$ gave $Q_1$ and $Q_2$ slightly more base drive at the peaks, pushing the efficiency up to $74\%$ at $17\text{ V}_{pp}$!)*

### Closing the Loop: Global Negative Feedback
With the open-loop amplifier finished, the final step was wrapping global negative feedback from the output node back to the inverting input (`Vin-`, the gate of $M_4$) while applying our signal to `Vin+` (the gate of $M_3$).

I used $R_4 = 200\text{ k}\Omega$ as the feedback resistor and $R_5 = 10\text{ k}\Omega$ as the shunt resistor, placed in series with a $C_1 = 10\ \mu\text{F}$ capacitor tied to $V_{EE}$.

Why spend $40$ units of our precious budget on $C_1$?
1. **AC Ground:** For AC signals (like our $1\text{ kHz}$ test tone), the $10\ \mu\text{F}$ capacitor acts as a short circuit to the $V_{EE}$ rail (which is AC ground), setting the closed-loop non-inverting gain to:

$$A_{v,closed} \approx 1 + \frac{R_4}{R_5} = 1 + \frac{200\text{ k}\Omega}{10\text{ k}\Omega} = 21\text{ V/V}$$

   In simulation, due to finite open-loop gain ($\sim 72\text{ dB}$), the exact closed-loop gain settled at $20.92\text{ V/V}$ ($26.41\text{ dB}$)—right in the middle of the $18\text{--}22$ window.
2. **100% DC Feedback:** At DC, the capacitor is an open circuit. That means no DC current flows through $R_5$, so $100\%$ of the DC output voltage is fed back to the inverting input ($f_{DC} = 1$). The feedback loop automatically forces the DC output offset to match the DC input ($0\text{ V}$). Because of this, the resting DC offset at the output was just **$223\ \mu\text{V}$**, ensuring our $17\text{ V}_{pp}$ swing was perfectly centered without wasting any headroom.

*[Insert Open-Loop vs Closed-Loop AC / Transient Plots here]*

Closing the feedback loop transformed the rest of the amplifier's metrics:
* **Linearity & THD:** Open-loop, the amplifier clipped on tiny inputs and had about $10\times$ higher harmonic distortion. With feedback applied, $\text{THD}$ at $1\text{ kHz}$ ($50\text{ mV}$ input) dropped to **$0.064\%$** (below the $0.08\%$ limit). Even when we injected noise sources in series with the bias resistors ($R_2$ and $R_3$), the closed-loop $\text{THD}$ barely moved, sitting at **$0.065\%$**.
* **Output Impedance:** Negative shunt-sampling feedback divides the output impedance by $(1 + a \cdot f)$. When we ran the open-circuit vs. loaded test, the closed-loop output resistance came out to just **$128\text{ m}\Omega$** (well below the $50\ \Omega$ requirement).
* **Real Audio Test:** Feeding an actual `.wav` audio file (`input.wav`) into the circuit produced an amplified `output.wav` with an identical normalized FFT spectrum and zero audible clipping or crossover distortion.

*[Insert Audio Waveform and Input/Output FFT Plots here]*

---

## What Didn't Go According to Plan (What I'd Fix Next Time)

While the Phase 2 circuit nailed the gain, swing, efficiency, $\text{THD}$, $R_{in}$, $R_{out}$, audio test, and cost budget, there were two areas where the architecture showed its flaws: **small-signal quiescent power** ($337\text{ mW}$ vs. the $190\text{ mW}$ target) and **PSRR** ($-25\text{ dB}$).

Looking back at the DC operating point table makes it obvious why the power consumption was high:
* In the MOSFET reference branch on the far left, the voltage divider ($R_1 = 20\text{ k}\Omega$, $R_2 = 200\text{ k}\Omega$) set $V_b = 8.18\text{ V}$. That gave the PMOS transistor $M_5$ a source-to-gate voltage of $V_{SG} = 10 - 8.18 = 1.82\text{ V}$, causing $M_5$ and $M_{12}$ to conduct **$5.75\text{ mA}$** of current continuously. Across a $20\text{ V}$ total supply ($\pm 10\text{ V}$), that single bias reference branch was quietly burning **$115\text{ mW}$** all by itself, even though the actual amplifier stages ($M_1\text{--}M_{16}$) only needed a few hundred microamps!
* On top of that, the BJT output stage bias network ($Q_5\text{--}Q_8$) and output pair ($Q_1, Q_2$) drew about $4\text{ mA}$ combined ($\sim 80\text{ mW}$). Simply resizing the $R_1/R_2$ divider or adding a source resistor to choke the current in $M_5$-$M_{12}$ down from $5.75\text{ mA}$ to $0.5\text{ mA}$ would immediately shave over $100\text{ mW}$ off the total power without hurting the amplifier's performance at all.

As for the $\text{PSRR}$, the culprit is the second stage ($M_{15}$) and the $R_1/R_2$ divider. Because $M_{15}$ is a common-source PMOS with its source tied directly to $V_{CC}$, any ripple on $V_{CC}$ modulates $M_{15}$'s $V_{SG}$ directly unless the gate (driven by the $M_8, M_9$ mirror) tracks $V_{CC}$ perfectly. And because the cascode bias $V_b$ comes from a resistor divider between $V_{CC}$ and $V_{EE}$, supply ripple couples straight into the cascode gates ($M_6, M_7$) as well. Replacing that resistor divider with a current-source-referenced bias and adding Miller compensation across $M_{15}$ would go a long way toward rejecting supply noise at higher frequencies.

Still, going from a pure BJT voltage amplifier in Phase 1 to a closed-loop hybrid MOSFET-BJT audio amplifier in Phase 2 was a great lesson in how real analog design works: every time you fix one parameter—like adding emitter degeneration for $R_{in}$, or switching to BJTs at the output for current drive—you end up paying for it somewhere else in the circuit.