---
title: Hole Probability and Carrier Energy Distributions
---

## Probability of a Hole

A hole is an empty electron state in the valence band.

- Electron occupation probability: $f(E)$.
- Hole probability: $1-f(E)$.

$$
1-f(E)=\frac{1}{1+\exp\left(\frac{E_F-E}{k_BT}\right)}
$$

At $E=E_F$ and $T>0$, both probabilities equal **$1/2$**.

## Maxwell–Boltzmann Approximation

When $E-E_F\gtrsim3k_BT$, the exponential term dominates the denominator of the Fermi function:

$$
f(E)=\frac{1}{1+\exp\left(\frac{E-E_F}{k_BT}\right)}
\approx
\boxed{\exp\left(-\frac{E-E_F}{k_BT}\right)}
$$

Similarly, for holes when $E_F-E\gtrsim3k_BT$:

$$
\boxed{1-f(E)\approx\exp\left(-\frac{E_F-E}{k_BT}\right)}
$$

> Use these approximations sufficiently far from $E_F$ on the appropriate side; they are inaccurate near $E_F$.

## Carrier Distributions in Energy

Multiply the density of states by the appropriate occupation probability:

$$
n_E(E)=g_c(E)f(E)
$$

$$
p_E(E)=g_v(E)[1-f(E)]
$$

These distributions describe **carriers per unit volume per unit energy**.

- Conduction electrons are concentrated near, but above, $E_C$.
- Holes are concentrated near, but below, $E_V$.
- Their distributions peak inside the bands because DOS is zero exactly at the band edges in the parabolic-band model.

Integrating gives the total carrier concentrations:

$$
n=\int_{E_C}^{\infty}n_E(E)\,dE,
\qquad
p=\int_{-\infty}^{E_V}p_E(E)\,dE
$$

> **Remember:** DOS × probability gives the carrier energy distribution; the area under that distribution gives the total concentration.