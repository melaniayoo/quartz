---
title: MOSFETs
---

## Purpose

ECE231 Lab 4 investigates an enhancement-mode NMOS transistor and how body bias changes its threshold voltage. Measurements of drain current versus gate-to-source voltage are used to extract the threshold voltage and the transconductance parameter.

The experiment uses **Q4, an NMOS in the CD4007UBE IC**.
![Lab 4](./images/ece231-lab4.png)

## MOSFET structure and terminals

An enhancement NMOS has heavily doped **n-type source and drain regions** in a **p-type body**. An insulating oxide separates the gate from the semiconductor. A sufficiently positive gate-to-source voltage attracts electrons to the surface beneath the oxide, creating an inversion channel.

| Terminal | Function |
| --- | --- |
| Gate, G | Controls channel formation through its electric field |
| Drain, D | Terminal through which conventional drain current enters in normal NMOS operation |
| Source, S | Supplies electrons to the channel |
| Body / substrate | Establishes the body potential and influences threshold voltage |

The gate draws approximately zero **steady-state** current because of the insulating oxide. Changing the gate voltage requires charging or discharging the gate capacitance.

## Voltage definitions

$$
V_{GS}=V_G-V_S,\qquad V_{DS}=V_D-V_S
$$

$$
V_{BS}=V_B-V_S,\qquad V_{SB}=-V_{BS}
$$

The source is the common reference in the lab circuit.

| Supply | Purpose |
| --- | --- |
| $V_{GG}$ | Sets the gate voltage |
| $V_{DD}$ | Supplies the drain circuit through a $1\,\mathrm{k\Omega}$ resistor and the ammeter |
| $V_{BB}$ | Sets the body bias, with its polarity arranged to make the body negative relative to the source |

> [!important] Supply voltage versus device voltage
> $V_{DD}$ is shared between the series resistor, ammeter, and MOSFET. Ignoring the small ammeter voltage drop,
> $$V_{DD}\approx V_{DS}+I_{DS}R_1.$$
> At $I_{DS}=3\,\mathrm{mA}$ and $V_{DS}=6\,\mathrm V$, a $1\,\mathrm{k\Omega}$ resistor requires approximately $V_{DD}=9\,\mathrm V$.

## Operating regions

For an enhancement NMOS with $V_{DS}\geq0$, the basic model gives three regions.

| Region | Conditions | Behavior |
| --- | --- | --- |
| Cutoff | $V_{GS}<V_T$ | No strong inversion channel, so $I_{DS}\approx0$ |
| Triode / linear / ohmic | $V_{GS}>V_T$ and $V_{DS}<V_{GS}-V_T$ | Channel remains continuous, and the device behaves approximately like a voltage-controlled resistor at small $V_{DS}$ |
| Saturation | $V_{GS}>V_T$ and $V_{DS}\geq V_{GS}-V_T$ | Channel pinches off near the drain, and the device behaves approximately like a voltage-controlled current source |

The boundary between triode and saturation is

$$
\boxed{V_{DS}=V_{GS}-V_T}.
$$

Pinch-off occurs while current continues flowing. In a real device, saturation current can increase slightly with $V_{DS}$ because of channel-length modulation.

## Threshold extraction

The manual uses the saturation model

$$
\boxed{I_{DS}=K_n(V_{GS}-V_T)^2}.
$$

Here $K_n$ is the manual's parameter convention. It incorporates the device's mobility, oxide capacitance, and channel geometry.

Taking the square root gives

$$
\sqrt{I_{DS}}=\sqrt{K_n}\,V_{GS}-\sqrt{K_n}\,V_T.
$$

Plot **$\sqrt{I_{DS}}$ vertically against $V_{GS}$ horizontally**, with a separate straight best-fit line for each body bias. For a fitted line $y=mx+b$,

$$
\boxed{V_T=-\frac{b}{m}},\qquad \boxed{K_n=m^2}.
$$

$V_T$ is the **horizontal-axis intercept** obtained by extrapolating the line to $\sqrt{I_{DS}}=0$. Use a horizontal-axis range that shows all four intercepts.

If current is entered in mA, the vertical-axis units are $\sqrt{\mathrm{mA}}$, the slope units are $\sqrt{\mathrm{mA}}/\mathrm V$, and $K_n$ has units $\mathrm{mA/V^2}$.

## Body effect

Making the body more negative relative to the source increases source–body reverse bias and the depletion charge beneath the gate. A higher gate voltage is required to establish inversion.

The manual models this using

$$
\boxed{V_T\approx V_{T0}+\gamma\left(\sqrt{\phi-V_{BS}}-\sqrt{\phi}\right)}.
$$

| Parameter | Meaning |
| --- | --- |
| $V_{T0}$ | Threshold voltage at $V_{BS}=0$ |
| $\gamma$ | Body-effect coefficient, controlling sensitivity to body bias |
| $\phi$ | Model parameter associated with the semiconductor potential |

A common textbook convention writes $\phi=2\phi_F$ and uses $V_{SB}=-V_{BS}$.

| Change | Consequence |
| --- | --- |
| More negative $V_{BS}$ | Higher $V_T$ |
| More negative $V_{BS}$ at fixed $V_{GS}$ | Lower current in the basic model |
| More negative $V_{BS}$ at fixed current | Higher required $V_{GS}$ |
| Higher $V_T$ | Transfer characteristic shifts toward higher $V_{GS}$ |

The measured thresholds increase from **1.17 V to 5.80 V** as $V_{BS}$ changes from 0 to −10 V. A plot of $V_T$ versus $V_{BS}$ should contain a smooth curve through the four extracted points. The trend is consistent with the square-root body-effect relationship.

## Extracting the transconductance parameter

Two methods are used.

**Equation method**, using the measured point closest to 3 mA and the corresponding extracted threshold,

$$
K_n=\frac{I_{DS}}{(V_{GS}-V_T)^2}.
$$

**Slope method**, using each $\sqrt{I_{DS}}$ versus $V_{GS}$ best-fit line,

$$
K_n=m^2.
$$

## Graphs to recognize

| Graph | Horizontal axis | Vertical axis | Purpose |
| --- | --- | --- | --- |
| Transfer characteristic | $V_{GS}$ | $I_{DS}$ | Shows gate-voltage control of current at fixed $V_{DS}$ |
| Output characteristic | $V_{DS}$ | $I_{DS}$ | Shows current versus drain voltage for fixed gate voltages |
| Linearized transfer plot | $V_{GS}$ | $\sqrt{I_{DS}}$ | Extracts $V_T$ and $K_n$ in saturation |
| Body-effect plot | $V_{BS}$ | $V_T$ | Shows threshold shift with body bias |

## Quiz reminders

- **Source–body short in the first measurement** establishes $V_{BS}=0$ and the reference threshold $V_{T0}$.
- **Triode current increases with $V_{DS}$**, approximately linearly at small $V_{DS}$.
- **Saturation behaves approximately as a voltage-controlled current source**.
- **$\gamma$ is the body-effect coefficient**.
- **The bulk terminal influences threshold voltage** through its potential relative to the source.
- **Enhancement NMOS is normally off** at $V_{GS}=0$. A depletion-mode NMOS has an existing channel and is normally on.
- **Higher $V_{DD}$ is needed as current rises** to maintain the specified $V_{DS}$ despite the increased resistor drop.
- **Check saturation before applying the square-law extraction**, using $V_{DS}\geq V_{GS}-V_T$.
