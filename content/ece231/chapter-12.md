---
title: Chapter 12 — Bipolar Junction Transistors
---

*Neamen §§12.1.1–12.3.4 and 12.4.1–12.4.4 *

## 12.1.1–4 How the two junctions interact

In a forward-active **NPN**, the forward-biased emitter junction lowers the barrier for electrons entering the p-base. They diffuse across the thin neutral base. The reverse-biased collector junction sweeps arriving electrons into the collector. This is why a reverse-biased junction can carry a large current here. The emitter supplies the carriers.

In a **PNP**, holes make the trip instead. Reverse the voltage polarities and conventional current directions. In either device, a junction is forward biased when its p-side is more positive.

### Sketch the base profile first (Figs. 12.4, 12.16–17)

Read from emitter to collector. Each forward-biased junction raises the adjacent minority concentration. Strong reverse bias brings it near zero.

| Mode | E–B | C–B | Total minority concentration across the base |
| --- | --- | --- | --- |
| Forward active | Forward | Reverse | High on left, nearly zero on right |
| Cutoff | Reverse | Reverse | Nearly zero at both edges |
| Saturation | Forward | Forward | High at both edges, usually unequal |
| Inverse active | Reverse | Forward | Nearly zero on left, high on right |

Swapping emitter and collector usually reduces gain because their doping and geometry differ.

### Output graphs and amplification (Figs. 12.7–12.12)

- **Common base** — At fixed $I_E$, ideal $I_C\approx\alpha I_E$ stays nearly flat as $V_{CB}$ increases.
- **Common emitter** — At fixed $I_B$, sketch saturation at low $V_{CE}$ and a plateau near $\beta I_B$ in forward active. Higher $I_B$ raises the plateau.
- **Load line** — Connect $(0,V_{CC}/R_C)$ and $(V_{CC},0)$ on the $I_C$ vs. $V_{CE}$ plot. The intersection gives the operating point. Increasing $I_C$ raises the resistor drop, so $V_{CE}=V_{CC}-I_CR_C$ falls. The collector voltage is inverted.

## 12.2.1–2 From concentration to current

Let $V_T=kT/q$, $x=0$ at the emitter edge and $x=x_B$ at the collector edge of the neutral NPN base. For steady state, uniform doping and negligible base field,

$$
\frac{d^2\delta n_B}{dx^2}=\frac{\delta n_B}{L_B^2},
\qquad L_B=\sqrt{D_B\tau_{B0}}.
$$

Unlike the long [[ECE231-Chapter-8|pn diode]], the finite base has **two junction boundaries**. Keep both exponentials. Define $a=\delta n_B(0)$ and $b=\delta n_B(x_B)$.

$$
a=n_{B0}(e^{V_{BE}/V_T}-1),\qquad
b=n_{B0}(e^{V_{BC}/V_T}-1),\qquad n_{B0}=\frac{n_i^2}{N_B}.
$$

$$
\delta n_B(x)=
\frac{a\sinh[(x_B-x)/L_B]+b\sinh(x/L_B)}{\sinh(x_B/L_B)}
\approx a+(b-a)\frac{x}{x_B}\quad (x_B\ll L_B).
$$

> [!tip] Fig. 12.14 — Check the vertical axis
> At the reverse-biased collector edge, total $n_B\approx0$, so excess $\delta n_B\approx-n_{B0}$. In the emitter, minority holes rise from equilibrium at the contact to a peak at the junction. In the long collector, holes recover from nearly zero toward equilibrium, $\delta p_C=-p_{C0}e^{-x''/L_C}$.

**Current comes from slope.** In forward active, use $-qD_B\,dn_B/dx$ for the positive electron current magnitudes at the two base edges. Recombination makes the collector-side slope less steep. For a thin base with negligible loss and $V_{BE}\gg V_T$,

$$
I_C\approx\frac{qAD_Bn_i^2}{N_Bx_B}e^{V_{BE}/V_T},
\qquad I_B=I_E-I_C.
$$

## 12.3.1–4 Current components and gain

For equal junction areas, using forward-active current magnitudes, $J_E=J_{nE}+J_{pE}+J_R$ and $J_C=J_{nC}+J_G+J_{pC0}$. The last two collector terms are reverse-junction leakage.

| Factor | NPN expression | Where gain is lost |
| --- | --- | --- |
| Emitter efficiency $\gamma$ | $J_{nE}/(J_{nE}+J_{pE})$ | Holes injected back into emitter |
| Base transport $\alpha_T$ | $J_{nC}/J_{nE}$ | Recombination in neutral base |
| Recombination factor $\delta$ | $(J_{nE}+J_{pE})/J_E$ | Recombination in E–B depletion region |

### 12.3.2–4 Calculate the gain (Table 12.3)

For $x_E\ll L_E$, $x_B\ll L_B$ and $V_{BE}\gg V_T$ under low injection,

$$
\gamma\approx\left(1+\frac{N_BD_Ex_B}{N_ED_Bx_E}\right)^{-1},
\qquad
\alpha_T\approx\frac{1}{\cosh(x_B/L_B)}
\approx 1-\frac12\left(\frac{x_B}{L_B}\right)^2.
$$

Heavy emitter doping suppresses hole back-injection. Halving the neutral base width cuts the fraction lost to base recombination by about four.

$$
\delta\approx\left(1+\frac{J_{r0}}{J_{s0}}e^{-V_{BE}/(2V_T)}\right)^{-1},
\qquad J_{s0}=\frac{qD_Bn_{B0}}{L_B\tanh(x_B/L_B)}.
$$

As $V_{BE}$ rises, electron injection grows faster than depletion recombination, so $\delta$ approaches 1. Surface recombination adds another loss near the emitter perimeter (Fig. 12.20).

$$
\alpha\approx\gamma\alpha_T\delta,\qquad
\beta=\frac{\alpha}{1-\alpha},\qquad
\alpha=\frac{\beta}{1+\beta}.
$$

**Example 12.7.** With $\gamma=0.9944$, $\alpha_T=0.9998$ and $\delta=0.99986$, the product is about $0.99406$, giving $\beta\approx167$. Emitter efficiency limits gain because it is farthest from 1. Keep extra digits until the last step.

## 12.4.1 Base-width modulation (Early effect)

At fixed $V_{BE}$, increasing collector–base reverse bias widens the depletion region into the base. The neutral base narrows, steepening the minority carrier gradient and increasing $I_C$.

- **Fig. 12.21** — Hold the emitter-side concentration fixed. Move the collector-side endpoint left.
- **Fig. 12.22** — Draw active curves with a small positive slope. Extend them back to $V_{CE}=-V_A$, where $V_A$ is a positive magnitude.

$$
g_o=\left.\frac{\partial I_C}{\partial V_{CE}}\right|_{V_{BE}}
=\frac{I_C}{V_A+V_{CE}},\qquad r_o=\frac{1}{g_o}.
$$

Example 12.8 gives $x_B=0.6482$ then $0.597\,\mu\mathrm{m}$ as $V_{CB}$ rises from 2 to 10 V. The corresponding current density rises from 3.195 to 3.469 $\mathrm{A/cm^2}$.

## 12.4.2 High injection (Figs. 12.23–25)

When injected electrons become comparable to the base doping, the hole density must also rise to maintain charge neutrality. More holes enter the emitter, lowering $\gamma$. At very high injection, the slope of $\ln I_C$ vs. $V_{BE}$ approaches $1/(2V_T)$ instead of $1/V_T$.

> [!tip] Sketch Fig. 12.24 — gain vs. collector current
> At low current, recombination lowers $\delta$. In the middle, gain reaches a broad plateau. At high current, back-injection lowers $\gamma$. The two ends fall for different reasons.

## 12.4.3 Emitter bandgap narrowing (Fig. 12.26)

Very heavy emitter doping reduces the effective bandgap. For a positive gap reduction $\Delta E_g$,

$$
p'_{E0}=\frac{n_i^2}{N_E}\exp\left(\frac{\Delta E_g}{kT}\right).
$$

The exponential can outweigh the larger denominator. In Example 12.9, increasing $N_E$ tenfold raises $p'_{E0}$ slightly. Extra back-injection can therefore reduce gain.

## 12.4.4 Current crowding (Figs. 12.27–29)

Base current flowing laterally through a resistive base lowers local $V_{BE}$ toward the emitter centre. Since injection depends exponentially on voltage, current concentrates near the edges closest to the base contacts. Sketch two edge peaks for symmetric contacts. Narrow, interdigitated emitter fingers shorten the lateral path and reduce local heating.
