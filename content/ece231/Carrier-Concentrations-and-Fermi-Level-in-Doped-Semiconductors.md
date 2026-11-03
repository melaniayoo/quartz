---
title: Carrier Concentrations and Fermi Level in Doped Semiconductors
---

## Equilibrium Carrier Concentrations

The same concentration equations apply to both intrinsic and extrinsic semiconductors under the **Maxwell–Boltzmann approximation**:

$$
n_0=N_C\exp\left(-\frac{E_C-E_F}{k_BT}\right)
$$

$$
p_0=N_V\exp\left(-\frac{E_F-E_V}{k_BT}\right)
$$

For Si at 300 K:

$$
N_C\approx2.8\times10^{19}\ \text{cm}^{-3},
\qquad
N_V\approx1.04\times10^{19}\ \text{cm}^{-3}
$$

## How Doping Shifts the Fermi Level

In the usual doping model, doping primarily changes **occupation probability through $E_F$**; the host-band DOS remains approximately unchanged.

| Material | Fermi level | Carrier concentrations |
| --- | --- | --- |
| Intrinsic | $E_F=E_{Fi}$, near midgap | $n_0=p_0=n_i$ |
| n-Type | $E_F>E_{Fi}$, closer to $E_C$ | More electrons, fewer holes |
| p-Type | $E_F<E_{Fi}$, closer to $E_V$ | More holes, fewer electrons |

At a fixed temperature, the equilibrium product remains:

$$
n_0p_0=n_i^2
$$

## Finding the Fermi Level

Rearrange the concentration equations:

$$
\boxed{E_C-E_F=k_BT\ln\left(\frac{N_C}{n_0}\right)}
$$

$$
\boxed{E_F-E_V=k_BT\ln\left(\frac{N_V}{p_0}\right)}
$$

- Increasing electron concentration moves $E_F$ **up toward $E_C$**.
- Increasing hole concentration moves $E_F$ **down toward $E_V$**.

These formulas require nondegenerate conditions: the relevant band edge should be at least about $3k_BT$ from $E_F$.

## Using Band Diagrams

Draw and label **$E_C$, $E_V$, $E_{Fi}$, and $E_F$** when solving semiconductor problems. Their relative positions help identify the semiconductor type and check the signs in the concentration equations.

> **Remember:** Higher $E_F$ means more electrons; lower $E_F$ means more holes.