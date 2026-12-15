---
title: Module 11 — BJT Carrier Profiles and Current Gain
---

## Sketch a forward-active PNP

The forward-biased emitter–base junction injects holes into the n-type base. They diffuse toward the reverse-biased collector junction, where the field sweeps them into the collector.

- **p-emitter** — Minority electrons peak at the base edge and fall toward equilibrium at the emitter contact.
- **n-base** — Minority holes fall from a high concentration at $x=0$ to nearly zero at $x=x_B$.
- **p-collector** — Minority electrons start near zero at the junction and rise toward equilibrium at the collector contact.

## From the base profile to current

Let $V_T=kT/q$ and $\delta p_B=p_B-p_{B0}$. The steady-state diffusion equation and boundary conditions are

$$
\frac{d^2\delta p_B}{dx^2}=\frac{\delta p_B}{L_B^2},
\qquad
\delta p_B(0)=p_{B0}(e^{V_{EB}/V_T}-1),
\qquad
\delta p_B(x_B)\approx -p_{B0}.
$$

> [!tip] Check the vertical axis
> At the collector edge, **total** hole density is nearly zero, so **excess** hole density is negative. For $x_B\ll L_B$, connect the endpoints with an almost straight line.

The slope gives $J_p=-qD_B\,d\delta p_B/dx$. Evaluate it at $0$ for $J_{Ep}$ and at $x_B$ for $J_{Cp}$. Recombination makes the slope less steep near the collector, so $J_{Cp}<J_{Ep}$.

## Three factors that limit gain

Neglecting collector leakage, the common-base gain is $\alpha_0\approx\gamma\alpha_T\delta$. Each factor describes a different loss.

| Factor | What reduces it? | How to improve it |
| --- | --- | --- |
| $\gamma=J_{Ep}/(J_{Ep}+J_{En})$ | Electrons injected back into the emitter | Dope the emitter much more heavily than the base |
| $\alpha_T=J_{Cp}/J_{Ep}$ | Holes recombining in the neutral base | Keep $x_B\ll L_B$ |
| $\delta=(J_{Ep}+J_{En})/(J_{Ep}+J_{En}+J_R)$ | Recombination in the emitter–base depletion region | Reduce $J_R$ relative to diffusion current |

**Thin-base check.** Since $\alpha_T\approx 1-\tfrac12(x_B/L_B)^2$, halving the base width cuts the fraction lost to base recombination by about four.

**Semilog graph.** As $V_{EB}$ increases, $J_{Ep}\propto e^{V_{EB}/V_T}$ rises twice as steeply on a log plot as $J_R\propto e^{V_{EB}/(2V_T)}$. Both increase, but recombination takes a smaller share of the emitter current, so $\delta$ approaches 1.
