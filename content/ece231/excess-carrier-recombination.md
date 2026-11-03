---
title: Excess Carrier Recombination
---

## Example: Illuminated p-Type Silicon

Given $N_A=10^{16}\ \text{cm}^{-3}$ and $n_i=10^{10}\ \text{cm}^{-3}$, assuming complete ionization:

$$
p_0\approx N_A=10^{16}\ \text{cm}^{-3}
$$

$$
n_0=\frac{n_i^2}{p_0}=10^4\ \text{cm}^{-3}
$$

If illumination increases the hole concentration by 10%, pair generation gives:

$$
\delta n=\delta p=0.1p_0=10^{15}\ \text{cm}^{-3}
$$

Therefore:

$$
p=p_0+\delta p=1.1\times10^{16}\ \text{cm}^{-3}
$$

$$
n=n_0+\delta n\approx10^{15}\ \text{cm}^{-3}
$$

> The same number of electrons and holes is added, but the **relative change in minority-carrier concentration** is much larger.

## Recombination After Light Is Turned Off

Excess electrons and holes recombine in pairs, returning the material toward equilibrium:

$$
n\rightarrow n_0,\qquad p\rightarrow p_0
$$

For a spatially uniform sample with no carrier transport, the simple band-to-band model gives:

$$
\frac{dn}{dt}=\alpha_r n_i^2-\alpha_r np
$$

- $\alpha_r n_i^2$: equilibrium thermal generation rate.
- $\alpha_r np$: total recombination rate.
- $\alpha_r$: recombination coefficient, in $\text{cm}^3/\text{s}$.

Substituting $n=n_0+\delta n$, $p=p_0+\delta p$, and $\delta n=\delta p$:

$$
\boxed{
\frac{d(\delta n)}{dt}
=-\alpha_r\delta n(n_0+p_0+\delta n)
}
$$

## Low-Level Injection

Low-level injection means the excess concentration is much smaller than the equilibrium **majority-carrier** concentration.

For p-type material:

$$
\delta n=\delta p\ll p_0,
\qquad n_0\ll p_0
$$

Therefore:

$$
\frac{d(\delta n)}{dt}\approx-\alpha_r p_0\delta n
=-\frac{\delta n}{\tau_{n0}}
$$

> Low-level injection can still produce a huge increase in minority carriers: $\delta n$ may greatly exceed $n_0$.

## Minority-Carrier Lifetime

| Material | Minority carrier | Lifetime in this model |
| --- | --- | --- |
| p-Type | Electrons | $\tau_{n0}=1/(\alpha_r p_0)$ |
| n-Type | Holes | $\tau_{p0}=1/(\alpha_r n_0)$ |

After illumination is removed, excess carriers decay exponentially under low-level injection:

$$
\boxed{\delta n(t)=\delta n(0)e^{-t/\tau_{n0}}}
\qquad \text{(p-type)}
$$

$$
\boxed{\delta p(t)=\delta p(0)e^{-t/\tau_{p0}}}
\qquad \text{(n-type)}
$$

Total concentration includes the equilibrium background:

$$
n(t)=n_0+\delta n(t),
\qquad
p(t)=p_0+\delta p(t)
$$

At $t=\tau$, approximately **37%** of the initial excess carriers remain.

## Excess Recombination Rate

Since recombination removes electrons and holes in pairs:

$$
\boxed{
R_n'=R_p'=
\begin{cases}
\dfrac{\delta n}{\tau_{n0}}, & \text{p-type}\\[6pt]
\dfrac{\delta p}{\tau_{p0}}, & \text{n-type}
\end{cases}
}
$$

These are **net excess recombination rates**, in $\text{cm}^{-3}\text{s}^{-1}$.

> **Remember:** In this model, higher majority-carrier concentration gives a shorter minority-carrier lifetime. As doping is reduced toward intrinsic conditions at fixed temperature, the lifetime increases, but the strongly doped approximations eventually stop applying.