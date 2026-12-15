---
title: Module 7 — MOS Capacitors and Band Bending
---

## How the gate controls the surface

The oxide blocks direct current, but the gate's electric field redistributes charge in the semiconductor. For a **p-type substrate**, compare $V_G$ with the flat-band voltage $V_{FB}$.

| Gate bias | Surface charge | Bands from bulk toward oxide |
| --- | --- | --- |
| $V_G<V_{FB}$ | **Accumulation** — holes gather at the surface | Bend upward |
| $V_G=V_{FB}$ | **Flat band** — no semiconductor space charge | Flat |
| $V_G>V_{FB}$, before strong inversion | **Depletion** — holes retreat, exposing fixed negative acceptors. Weak inversion begins as electrons outnumber holes at the surface. | Bend downward |
| $V_G\ge V_T$ | **Strong inversion** — a mobile electron layer forms above the depleted region | Bend further downward than at flat band |

> [!tip] Sketching the bands
> Draw the semiconductor Fermi level flat. Move $E_C$, $E_i$ and $E_V$ together. Positive surface potential lowers electron energy by $q\phi_s$, so $E_C$ approaches $E_F$ and the electron concentration rises.

## Why depletion width levels off

At threshold, the surface electron density equals the bulk hole density, $n_s=p_0\approx N_A$.

$$
\phi_s=2\phi_{fp},\qquad
\phi_{fp}=\frac{kT}{q}\ln\left(\frac{N_A}{n_i}\right)
$$

$$
x_{dT}=\sqrt{\frac{4\varepsilon_s\phi_{fp}}{qN_A}}
$$

Sketch $x_d$ rising from zero at flat band and leveling off near $x_{dT}$. Above threshold, extra gate charge mainly attracts more inversion electrons. They screen the bulk from the additional field.

## Why zero gate bias can still bend the bands

The metal and semiconductor can have different work functions. Doping changes the semiconductor Fermi level and therefore the work-function difference $\phi_{ms}$. Fixed interface charge $Q'_{ss}$ also shifts flat band.

$$
C_{ox}=\frac{\varepsilon_{ox}}{t_{ox}},\qquad
V_{FB}=\phi_{ms}-\frac{Q'_{ss}}{C_{ox}}
$$

Here $C_{ox}$ is capacitance per unit area. **Positive interface charge shifts $V_{FB}$ left** because the gate needs a more negative voltage to cancel its field. If $\phi_{ms}=0$ and $V_{FB}>0$, the trapped charge must be negative.
