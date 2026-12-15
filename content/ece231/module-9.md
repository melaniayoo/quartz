---
title: Module 9 — MOSFET Operation and I–V Curves
---

## Is there a channel at zero gate bias?

| Device | Enhancement mode (normally off) | Depletion mode (normally on) | Channel forms when |
| --- | --- | --- | --- |
| NMOS, electrons | $V_{TN}>0$ | $V_{TN}<0$ | $V_{GS}>V_{TN}$ |
| PMOS, holes | $V_{TP}<0$ | $V_{TP}>0$ | $V_{GS}<V_{TP}$ |

For NMOS, positive oxide charge can shift $V_{TN}$ below zero. A channel then exists at $V_{GS}=0$, and a sufficiently negative gate voltage removes it.

## NMOS operating regions

Define the gate overdrive $V_{OV}=V_{GS}-V_{TN}$ and $K_n=\mu_n C_{ox}W/L$. For an ideal long-channel device with $V_{DS}\ge 0$, check cutoff first.

| Region | Condition | Drain current $I_{DS}$ |
| --- | --- | --- |
| Cutoff | $V_{OV}\le 0$ | $\approx 0$ |
| Linear (triode) | $0\le V_{DS}<V_{OV}$ | $K_n(V_{OV}V_{DS}-V_{DS}^2/2)$ |
| Saturation | $V_{DS}\ge V_{OV}>0$ | $K_nV_{OV}^2/2$ |

## Why the output curve flattens

At fixed $V_{GS}$ above threshold, sketch $I_{DS}$ against $V_{DS}$.

1. **Small drain voltage** — The channel acts like a resistor. The initial slope is $K_nV_{OV}$.
2. **Increasing drain voltage** — $V_{GD}=V_{GS}-V_{DS}$ falls. Fewer electrons remain near the drain, so the channel tapers and the curve bends downward.
3. **Pinch-off** — At $V_{GD}=V_{TN}$, inversion charge vanishes at the drain end. The curve reaches its knee at $V_{DS}=V_{GS}-V_{TN}$.
4. **Saturation** — Extra voltage drops mainly across the depleted region. Its field sweeps electrons into the drain, so current continues even after pinch-off.

> [!tip] Sketch a second curve
> Double the overdrive. The initial slope doubles, the knee moves twice as far right, and the saturation current quadruples. On a transfer plot of $I_{DS}$ vs. $V_{GS}$, look for linear growth at small fixed $V_{DS}$ and quadratic growth in saturation.

## PMOS shortcut

Use the same table with $I_{SD}$, $V_{SD}$ and $K_p=\mu_p C_{ox}W/L$. The overdrive is $V_{SG}+V_{TP}$ using the signed threshold. For enhancement PMOS, this becomes $V_{SG}-|V_{TP}|$.
