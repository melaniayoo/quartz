---
title: Module 10 — BJT Operation and Current Gain
---

## Identify the operating region

A BJT has a thin base between the emitter and collector. For either PNP or NPN, a junction is forward biased when its p-side is at a higher potential than its n-side.

| Region | Emitter–base | Collector–base | Behaviour |
| --- | --- | --- | --- |
| Forward active | Forward | Reverse | Amplification |
| Saturation | Forward | Forward | Both ends inject carriers |
| Cutoff | Reverse | Reverse | Only leakage remains |
| Inverted | Reverse | Forward | Collector acts as injector |

## Follow the holes in a forward-active PNP

1. **Emitter** — Forward bias lowers the emitter–base barrier. The heavily doped $p^+$ emitter injects holes into the n-type base.
2. **Base** — Holes are minority carriers here. They diffuse across the thin base, and a small fraction recombines with electrons.
3. **Collector** — The reverse-biased junction's electric field sweeps arriving holes into the p-type collector.

> [!tip] Sketch the hole concentration across the neutral base
> Put the emitter on the left. Draw $p_n(x)$ high at the emitter edge and nearly zero at the collector edge. For $W_B\ll L_p$, the drop is almost linear. At fixed edge concentrations, a thinner base gives a steeper slope and larger hole diffusion current, $J_p=-qD_p\,dp_n/dx$.

## Where base current comes from

Using current magnitudes, $I_E=I_C+I_B$. In the lecture's PNP notation,

$$
I_B=\underbrace{I_{En}}_{\text{electrons entering emitter}}
+ \underbrace{(I_{Ep}-I_{Cp})}_{\text{base recombination}}
- \underbrace{I_{Cn}}_{\text{collector leakage}}.
$$

## Why a thin base and heavy emitter doping give high gain

- **Emitter injection efficiency** $\gamma=I_{Ep}/I_E$. When $N_E\gg N_B$, holes dominate the emitter current and $\gamma$ approaches 1.
- **Base transport factor** $\alpha_T=I_{Cp}/I_{Ep}$. When $W_B\ll L_p$, most injected holes survive the trip and $\alpha_T$ approaches 1.

Amplifiers are named for the shared terminal. The three configurations are common base, common emitter and common collector. Neglecting collector leakage,

$$
\alpha_0=\frac{I_C}{I_E}\approx\gamma\alpha_T,
\qquad
\beta_0=\frac{I_C}{I_B}=\frac{\alpha_0}{1-\alpha_0}.
$$

**Gain check.** If common-base gain $\alpha_0$ rises from 0.98 to 0.99, common-emitter gain $\beta_0$ rises from 49 to 99. At fixed emitter current, the base current has halved.
