---
title: Nonequilibrium Semiconductors
---

## Equilibrium vs. Nonequilibrium

At thermal equilibrium:

- Carrier concentrations $n_0$ and $p_0$ are independent of time.
- The Fermi level $E_F$ is constant with position.
- For nondegenerate material:

$$
n_0p_0=n_i^2
$$

External stimulation, such as illumination, can drive a semiconductor **out of equilibrium**.

> A steady state is not necessarily thermal equilibrium: concentrations can remain constant while external generation continues.

## Optical Generation of Excess Carriers

Absorbed photons with sufficient energy can excite electrons from the valence band into the conduction band:

$$
E_{\mathrm{photon}}=h\nu>E_g
$$

Each excitation creates an **electron–hole pair**.

Total carrier concentrations become:

$$
\boxed{n=n_0+\delta n},
\qquad
\boxed{p=p_0+\delta p}
$$

- $\delta n$: excess electron concentration.
- $\delta p$: excess hole concentration.

For pair generation without carrier separation or unequal removal:

$$
\delta n=\delta p
$$

Equal excess concentrations do **not** mean equal total concentrations, since $n_0$ and $p_0$ may differ.

Under excess pair excitation:

$$
np=(n_0+\delta n)(p_0+\delta p)>n_i^2
$$

> Do not apply the equilibrium mass-action law to the total nonequilibrium concentrations.

## Generation and Recombination

Electrons and holes are generated in pairs, so their optical generation rates are equal:

$$
\boxed{g_n'=g_p'}
$$

Recombination removes one conduction electron and one hole, so their recombination rates are also equal.

In a simple band-to-band model, the total recombination rate is:

$$
R=\alpha_rnp
$$

where $\alpha_r$ is the recombination coefficient. Subtracting the equilibrium recombination rate gives:

$$
\boxed{R_{\mathrm{net}}=\alpha_r(np-n_i^2)}
$$

Generation and recombination rates have units of $\text{cm}^{-3}\text{s}^{-1}$.

## Steady State

Under uniform illumination with no net carrier transport, steady state occurs when external generation balances net recombination:

$$
\boxed{g'=R_{\mathrm{net}}}
$$

Carrier concentrations then remain constant even though generation and recombination continue.

> **Remember:** Light creates pairs, recombination removes pairs, and their balance determines the steady excess-carrier concentration.