---
title: Chapter 10 - Fundamentals of the Metal-Oxide-Semiconductor Field Effect Transistor
---

*Neamen §§10.1.1–10.1.2, 10.1.4–10.1.6 §§10.2–10.3.2 *

## 10.1.1 Read the band diagram (Figs. 10.4–10.7)

The gate field redistributes semiconductor charge through the insulating oxide. Read the bands **from the bulk toward the oxide**. Keep the semiconductor $E_F$ flat and bend $E_C$, $E_i$ and $E_V$ together.

| Gate voltage | Surface bands | p-type body | n-type body |
| --- | --- | --- | --- |
| Above $V_{FB}$ | Down, bringing $E_C$ closer to $E_F$ | Holes leave, exposing negative acceptors. Electrons eventually invert the surface. | Electrons accumulate |
| At $V_{FB}$ | Flat | No net space charge | No net space charge |
| Below $V_{FB}$ | Up, bringing $E_V$ closer to $E_F$ | Holes accumulate | Electrons leave, exposing positive donors. Holes eventually invert the surface. |

**Sketch check.** When $E_i$ crosses $E_F$ at the surface, the surface changes carrier type. Strong inversion requires further bending until the surface minority density equals the bulk majority density.

## 10.1.2 Depletion width and threshold (Figs. 10.8–10.11)

Use $N=N_A$ for a p-body or $N=N_D$ for an n-body. The bulk Fermi potential magnitude is $\phi_F=(kT/q)\ln(N/n_i)$.

$$
x_d=\sqrt{\frac{2\varepsilon_s|\phi_s|}{qN}},
\qquad
x_{dT}=\sqrt{\frac{4\varepsilon_s\phi_F}{qN}}
$$

At threshold, $\phi_s=+2\phi_{fp}$ for a p-body and $-2\phi_{fn}$ for an n-body. Above threshold in strong inversion, extra gate charge mainly attracts mobile minority carriers. They screen the bulk, so $x_d$ stays near $x_{dT}$.

**Fig. 10.11.** Heavier doping reduces $x_{dT}$ because each unit of depth exposes more ions. Yet the maximum depletion charge magnitude $Q_D=qNx_{dT}$ increases.

## 10.1.4 Work-function difference

The gate and semiconductor can have different work functions, so bands can bend even at $V_G=0$. Using the textbook's oxide-referenced quantities,

$$
\phi_{ms}=\phi'_m-\left(\chi'+\frac{E_g}{2q}
+\begin{cases}
\phi_{fp} & \text{p-body}\\
-\phi_{fn} & \text{n-body}
\end{cases}\right).
$$

For a fixed gate, increasing $N_A$ lowers $\phi_{ms}$ while increasing $N_D$ raises it (Fig. 10.16). For a p-body with an ideal polysilicon gate, $n^+$ gives $-E_g/(2q)-\phi_{fp}$ and $p^+$ gives $E_g/(2q)-\phi_{fp}$.

## 10.1.5 Flat-band voltage

$$
V_G=V_{ox}+\phi_s+\phi_{ms},\qquad
C_{ox}=\frac{\varepsilon_{ox}}{t_{ox}},\qquad
V_{FB}=\phi_{ms}-\frac{Q'_{ss}}{C_{ox}}
$$

At flat band, $\phi_s=0$ and the semiconductor has no net charge. The gate still balances fixed oxide charge, $Q'_m=-Q'_{ss}$, so the oxide can sustain a voltage. Convert a count of positive charges per $\mathrm{cm^2}$ to $\mathrm{C/cm^2}$ by multiplying by $q$.

## 10.1.6 Threshold voltage

At the onset of strong inversion, neglect the thin inversion sheet's charge. Use the positive magnitude $Q_D$ for each body and capacitance per unit area.

$$
\begin{aligned}
V_{TN}&=V_{FB}+2\phi_{fp}+\frac{Q_D}{C_{ox}}\\
V_{TP}&=V_{FB}-2\phi_{fn}-\frac{Q_D}{C_{ox}}
\end{aligned}
$$

> [!tip] Read Fig. 10.21
> At fixed doping, more positive oxide charge shifts both $V_{FB}$ and $V_{TN}$ down by $\Delta Q'_{ss}/C_{ox}$. It already attracts electrons, so less gate voltage is needed. In Example 10.4, $V_{TN}=-0.262$ V means the electron channel exists at zero gate bias. This is depletion-mode NMOS.

## 10.1.6 PMOS threshold (Fig. 10.22)

Positive oxide charge repels holes in an n-type body. A more negative gate voltage is needed to form a hole channel, so $V_{TP}$ shifts downward. Example 10.5 gives $V_{TP}\approx-0.30$ V. This PMOS is off at $V_{GS}=0$.

## 10.2.1–2 Sketch the MOS C–V curve (Figs. 10.23–10.29)

A small AC signal probes $C'=dQ'_G/dV_G$ at each DC gate voltage. Ask **where the charge responding to the AC signal sits**. Sweep $V_G$ from negative to positive on a p-type substrate.

| Region | Charge that responds | Capacitance per area |
| --- | --- | --- |
| Accumulation | Holes at the oxide interface | Near $C_{ox}=\varepsilon_{ox}/t_{ox}$ |
| Depletion | The depletion edge moves deeper as holes retreat | Falls as $x_d$ grows |
| Low-frequency inversion | Electrons enter or leave the surface layer | Rises back toward $C_{ox}$ |
| High-frequency inversion | Inversion charge barely changes, so the depletion edge responds | Stays near $C'_{\min}$ |

In depletion, the oxide and semiconductor capacitances act in series.

$$
C'=\left(\frac{1}{C_{ox}}+\frac{x_d}{\varepsilon_s}\right)^{-1},
\qquad
C'_{\min}=\left(\frac{1}{C_{ox}}+\frac{x_{dT}}{\varepsilon_s}\right)^{-1}
$$

Mark flat band on the falling branch, where $C'_{\min}<C'_{FB}<C_{ox}$. For an n-type substrate, reverse the voltage direction. Accumulation is on the positive side.

> [!tip] Why do the curves split only in inversion?
> The DC inversion layer still exists at high frequency. Minority carrier diffusion and thermal generation take too long to change its charge during one AC cycle. Majority carriers in accumulation respond much faster.

## 10.2.3 Fixed charge vs. interface traps

- **Fixed charge (Fig. 10.30)** shifts the whole curve by $\Delta V_{FB}=-\Delta Q'_{ss}/C_{ox}$. Positive charge shifts it left without changing its shape.
- **Interface traps (Figs. 10.31–10.33)** exchange electrons with silicon. Empty donors are positive and filled acceptors are negative. On a p-body, net trap charge goes from positive in accumulation through zero at midgap to negative in inversion. The changing voltage shift stretches the curve horizontally.

## 10.3.1 Which devices conduct at zero gate bias?

| Device | Body and channel | Enhancement, normally off | Depletion, normally on |
| --- | --- | --- | --- |
| NMOS | p-body, electrons | $V_{TN}>0$ | $V_{TN}<0$ |
| PMOS | n-body, holes | $V_{TP}<0$ | $V_{TP}>0$ |

## 10.3.2 Match channel shape to drain current (Fig. 10.39)

For an ideal long-channel NMOS with source tied to body and $V_{DS}\ge0$, let $u=V_{GS}-V_{TN}$. Neamen includes the factor of two in $K_n=\mu_n C_{ox}W/(2L)$.

| Region | Condition | $I_D$ |
| --- | --- | --- |
| Cutoff | $u\le0$ | $\approx0$ |
| Linear | $0\le V_{DS}<u$ | $K_n(2uV_{DS}-V_{DS}^2)$ |
| Saturation | $V_{DS}\ge u>0$ | $K_nu^2$ |

1. **Small drain bias** — Channel charge is nearly uniform. The initial slope is $2K_nu$.
2. **Tapering** — As $V_{DS}$ rises, $V_{GD}$ falls. Fewer electrons remain near the drain, so the curve flattens.
3. **Pinch-off** — At $V_{GD}=V_{TN}$, inversion charge vanishes at the drain end. Mark the knee at $V_{DS}=u$.
4. **Saturation** — The field sweeps electrons across the depleted gap to the drain. Current continues even though the ideal curve has zero slope.

**Graph check (Figs. 10.40 and 10.42).** Double the overdrive. The initial slope doubles, the knee moves twice as far right and the plateau rises fourfold. A depletion NMOS already has a conducting curve at $V_{GS}=0$.
