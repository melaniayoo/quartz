---
title: Density of States and Fermi Function
---

## Determining Carrier Concentrations

To find the number of carriers, combine:

- **Density of states, $g(E)$:** available states per unit volume per unit energy.
- **Fermi function, $f(E)$:** probability that a state is occupied by an electron.

> **Available states × occupation probability = occupied states.**

Electron and hole concentrations are:

$$
n=\int_{E_C}^{\infty}g_c(E)f(E)\,dE
$$

$$
p=\int_{-\infty}^{E_V}g_v(E)[1-f(E)]\,dE
$$

A hole corresponds to an empty electron state, so its probability is **$1-f(E)$**.

## Density of States (DOS)

For three-dimensional parabolic bands:

$$
g_c(E)=\frac{4\pi}{h^3}(2m_n^*)^{3/2}\sqrt{E-E_C},
\qquad E\ge E_C
$$

$$
g_v(E)=\frac{4\pi}{h^3}(2m_p^*)^{3/2}\sqrt{E_V-E},
\qquad E\le E_V
$$

- DOS increases as we move farther into either band.
- Larger DOS effective mass gives more available states.
- In the ideal bandgap, **$g(E)=0$**.
- Typical DOS units: $\text{cm}^{-3}\text{eV}^{-1}$.

## Fermi–Dirac Function

Electrons obey the **Pauli exclusion principle**: each quantum state, including spin, holds at most one electron.

The electron occupation probability is:

$$
\boxed{f(E)=\frac{1}{1+\exp\left(\frac{E-E_F}{k_BT}\right)}}
$$

- $E_F$: Fermi level.
- $k_B=8.62\times10^{-5}\ \text{eV/K}$.
- $T$: absolute temperature in kelvin.

Use consistent energy units for $E$, $E_F$, and $k_BT$.

### At 0 K

The distribution becomes a step:

$$
f(E)=
\begin{cases}
1,&E<E_F\\
0,&E>E_F
\end{cases}
$$

States below $E_F$ are occupied; states above it are empty.

### Above 0 K

- Some electrons occupy states above $E_F$, leaving vacancies below it.
- Higher temperature broadens the transition around $E_F$.
- At any $T>0$:

$$
\boxed{f(E_F)=\frac12}
$$

> **Remember:** $f(E)$ describes occupation probability, not the number of states. Even if $f(E)$ is nonzero in the bandgap, there are no carriers there because $g(E)=0$.