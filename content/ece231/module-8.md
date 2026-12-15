---
title: Module 8 — MOS Threshold, C–V Curves and NMOS
---

## Threshold voltage

Strong inversion begins when the gate supplies enough voltage to bend the bands and support the maximum depletion charge. Let $\phi_{fp}$ and $\phi_{fn}$ be positive Fermi potential magnitudes. Use the depletion charge magnitude $|Q'_{SD,\max}|$ for the corresponding body.

$$
\begin{aligned}
V_{TN}&=V_{FB}+2\phi_{fp}+\frac{|Q'_{SD,\max}|}{C_{ox}}\\
V_{TP}&=V_{FB}-2\phi_{fn}-\frac{|Q'_{SD,\max}|}{C_{ox}}
\end{aligned}
$$

NMOS attracts electrons to a p-type body. PMOS attracts holes to an n-type body, reversing the signs of the band bending and oxide voltage relative to flat band.

## Sketching C–V for a p-type body

Sweep $V_G$ from negative to positive. Capacitance measures how much gate charge changes for a small voltage change. All capacitances below are per unit area.

| Region | Curve | Physical reason |
| --- | --- | --- |
| Accumulation | High, near $C_{ox}=\varepsilon_{ox}/t_{ox}$ | Holes respond right at the oxide interface. |
| Depletion | Falls toward $C_{\min}$ | The depletion edge moves deeper, increasing the effective charge separation. |
| Inversion, low frequency | Rises toward $C_{ox}$ | Minority electrons can follow the AC signal. |
| Inversion, high frequency | Stays near $C_{\min}$ | Generation and diffusion cannot supply electrons fast enough. |

In depletion, the oxide and depletion capacitances act in series. Use $x_d=x_{dT}$ at threshold to find $C_{\min}$.

$$
C'=\left(\frac{1}{C_{ox}}+\frac{x_d}{\varepsilon_s}\right)^{-1}
$$

> [!tip] High frequency
> The DC inversion layer still exists. Its charge barely changes during one AC cycle, so the measured capacitance stays low.

## How defects change the curve

$$
V_{FB}=\phi_{ms}-\frac{Q'_{SS}}{C_{ox}}
$$

**Fixed charge** shifts the whole curve. Positive charge shifts it left, negative charge shifts it right. **Interface traps** change charge as the bands bend, stretching the curve along the voltage axis.

| Trap | Empty | Filled with an electron |
| --- | --- | --- |
| Donor-like, lower half of gap | Positive | Neutral |
| Acceptor-like, upper half of gap | Neutral | Negative |

## Enhancement NMOS

At $V_{GS}=0$, no conducting channel connects the two $n^+$ regions. Above $V_{TN}$, an electron inversion layer connects source and drain. With $V_{DS}>0$, electrons move **source to drain** and conventional current flows **drain to source**.
