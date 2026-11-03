---
title: 3-ph Circuits and PF Improvement
---

## What This Lab Was About

In Lab 2, I investigated **Y-connected and Δ-connected three-phase resistive loads**, the importance of the **neutral wire**, and **power factor improvement** using capacitors connected in parallel with a single-phase motor.

I used a DMM and the LabVolt data acquisition interface (DAI) to measure voltage, current, and power. The oscilloscope showed the waveforms over time, while the phasor analyzer showed their relative magnitudes and phase angles.

> All voltage and current magnitudes below are RMS values.

## 1. Y-Connected Resistive Load

### What I Did

- Configured each phase for an assigned resistance of approximately **171 Ω**.
- Measured the actual resistances with a DMM: **172.3 Ω, 171 Ω, and 169.1 Ω**.
- Connected the resistors in Y, with their common point connected to the supply neutral.
- Applied approximately **104 V line-to-line** and recorded voltage, current, power, waveforms, and phasors.
- Compared a nearly balanced load with an unbalanced load, both with and without the neutral connection.

The DMM measurements checked the resistor settings and accounted for small differences between nominal and actual resistance.

### Line and Phase Quantities

- **Line voltage:** voltage between two supply lines.
- **Load phase voltage:** voltage across one load branch.
- **Line current:** current in a supply wire.
- **Phase current:** current through one load branch.

For a balanced Y load:

$$
V_L=\sqrt{3}V_\phi,\qquad I_L=I_\phi
$$

Using the assumed line voltage and measured first-phase resistance:

$$
V_\phi=\frac{104}{\sqrt{3}}\approx60.04\text{ V}
$$

$$
I_\phi=\frac{60.04}{172.3}\approx0.35\text{ A}
$$

For the nearly balanced resistive load, the three voltage phasors were approximately **120° apart**, and each branch current was approximately **in phase with its branch voltage**. Small resistance differences meant the currents were not perfectly identical.

### Why the Neutral Wire Matters

I changed the resistances to **1200 Ω, 600 Ω, and 300 Ω** to create an unbalanced load.

| Load condition | Load phase voltages | Neutral current |
| --- | --- | --- |
| Balanced, neutral connected | Approximately equal | Ideally zero |
| Unbalanced, neutral connected | Remain approximately equal | Nonzero |
| Unbalanced, neutral disconnected | Become unequal as the load common point shifts | No current through the open neutral wire |

With neutral connected, the common point is held at the supply neutral potential. Different resistances therefore draw different currents at approximately the same phase voltage.

Without neutral, the common point **floats**. Its voltage shifts relative to the supply neutral, changing the voltage across each resistor. I measured a neutral displacement voltage of **23.46 V**.

> The neutral wire stabilizes the phase voltages of an unbalanced Y load. An open neutral can expose some branches to excessive voltage.

Neutral current comes from the **phasor sum** of the phase currents, not the sum of their RMS magnitudes:

$$
|\underline I_N|=|\underline I_1+\underline I_2+\underline I_3|
$$

## 2. Δ-Connected Resistive Load

### What I Did

I reconnected the three resistive branches in a closed triangle, measured line and branch currents, and used the **two-wattmeter method** to measure total active power.

For a balanced Δ load:

$$
V_L=V_\phi,\qquad I_L=\sqrt{3}I_\phi
$$

Each branch is directly across two supply lines. Using the assumed values:

$$
I_\phi=\frac{104}{171}\approx0.608\text{ A}
$$

$$
I_L=\sqrt{3}(0.608)\approx1.05\text{ A}
$$

The recorded measurements were approximately **100.4 V**, **0.587 A branch current**, and **1.027 A line current**, consistent with the expected relationships.

The line current is the phasor difference of two branch currents. For a balanced Δ load, its magnitude is √3 times the branch current, with a **30° displacement** relative to the corresponding branch current.

### Y vs. Δ: What to Remember

| Balanced load | Y connection | Δ connection |
| --- | --- | --- |
| Phase voltage | $V_L/\sqrt{3}$ | $V_L$ |
| Line current | $I_\phi$ | $\sqrt{3}I_\phi$ |
| Neutral connection | Possible at common point | No neutral point |

For the **same line voltage and resistance per branch**, Δ draws three times the total active power of Y:

$$
P_Y=\frac{V_L^2}{R},\qquad P_\Delta=\frac{3V_L^2}{R}
$$

This happens because each Δ branch receives √3 times the voltage of a Y branch, and resistor power is proportional to voltage squared.

## 3. Measuring Three-Phase Power

In the Y experiment, the **three-wattmeter method** measured each phase separately:

$$
P_{\text{total}}=P_1+P_2+P_3
$$

In the three-wire Δ experiment, the **two-wattmeter method** gave:

$$
P_{\text{total}}=W_1+W_2
$$

The two readings were approximately **89.26 W and 88.80 W**, giving **178.06 W** total. These are measurement contributions; each does not represent the power of one individual Δ branch.

For a balanced sinusoidal three-phase load:

$$
P=\sqrt{3}V_LI_L\cos\phi
$$

Here, $\phi$ is the angle between the **load phase voltage and its phase current**. For an ideal resistive load, $\phi=0$ and PF = 1.

## 4. Power Factor Improvement

### What I Did

- Ran a **single-phase capacitor-start motor at no mechanical load**, supplied at approximately 120 V, 60 Hz.
- Measured the initial voltage, supply current, active power, and power factor.
- Added external capacitors **in parallel with the motor**, increasing total capacitance step by step.
- Recorded the measurements and plotted power factor and supply current against capacitance.

The motor's nameplate ratings were **175 W, 1715 rpm, 120 V, and 4.6 A**. The rated power is a nameplate value, not the electrical input power measured during this no-load test.

### Why the Motor Had a Low Power Factor

The motor requires magnetizing current even without a mechanical load. Its input current therefore lagged the voltage substantially.

The recorded phase angle was **78.86°**:

$$
\text{PF}=\cos(78.86^\circ)\approx0.193
$$

This agrees approximately with the separately recorded meter value of **0.196 lagging**.

For a sinusoidal single-phase load:

$$
S=VI,\qquad P=VI\cos\phi,\qquad Q=VI\sin\phi
$$

### How Parallel Capacitors Help

A capacitor draws current that **leads** its voltage. This offsets part of the motor's lagging reactive current, so the supply delivers less reactive current.

$$
Q_{\text{supply}}=Q_{\text{motor}}-\omega CV^2,
\qquad\omega=2\pi f
$$

For capacitors in parallel:

$$
C_{\text{total}}=C_1+C_2+\cdots
$$

### My Results

| Quantity | No external capacitance | With 46.2 μF added |
| --- | --- | --- |
| Supply voltage | 118.1 V | 119.3 V |
| Power factor | 0.196 | 0.420 |
| Supply current | 3.347 A | 1.778 A |
| Active input power | 77.61 W | 89.07 W |

The power factor improved and supply current decreased by approximately **47%**. Unity power factor was not reached with the available capacitance.

The measured active power increased somewhat. Ideal power factor correction mainly reduces reactive power and supply current; it does **not inherently reduce the motor's real-power requirement**. These measurements should not be interpreted as a reduction in active input power.

> The external correction capacitors are different from the motor's internal starting capacitor. The starting capacitor helps create starting torque; the external bank improves the power factor seen by the supply.

## Main Things to Remember

- **Y:** $V_L=\sqrt{3}V_\phi$ and $I_L=I_\phi$ for a balanced load.
- **Δ:** $V_L=V_\phi$ and $I_L=\sqrt{3}I_\phi$ for a balanced load.
- Balanced three-phase currents cancel at neutral; unbalanced currents generally do not.
- An unbalanced Y load without neutral can develop unequal branch voltages.
- A resistive branch has voltage and current in phase; an inductive motor draws lagging current.
- Parallel capacitors reduce the reactive current demanded from the supply, improving PF and reducing supply current.
- Use measured resistance for accurate predictions, and distinguish expected values from recorded measurements.

### Experimental Setup

![ECE260 Lab 2](./images/ece-260-lab-2.jpeg)
![ECE260 Lab 2](./images/ece-260-lab-2(1).jpeg)
![ECE260 Lab 2](./images/ece-260-lab-2(2).jpeg)