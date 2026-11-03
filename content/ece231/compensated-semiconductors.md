---
title: Compensated Semiconductors
---

## Compensated Semiconductors

A **compensated semiconductor** contains both donors and acceptors. The net doping determines its type:

| Condition | Type | Majority carriers | Majority-carrier concentration |
| --- | --- | --- | --- |
| $N_D>N_A$ | n-Type | Electrons | $n_0\approx N_D-N_A$ |
| $N_A>N_D$ | p-Type | Holes | $p_0\approx N_A-N_D$ |

Donors and acceptors compensate for each other, so use their **difference**, not their sum.

## Charge Neutrality

In an electrically neutral semiconductor, total negative charge equals total positive charge:

$$
\boxed{n_0+N_A^-=p_0+N_D^+}
$$

Assuming complete dopant ionization:

$$
N_D^+=N_D,\qquad N_A^-=N_A
$$

Therefore:

$$
\boxed{n_0-p_0=N_D-N_A}
$$

At thermal equilibrium, for nondegenerate material:

$$
\boxed{n_0p_0=n_i^2}
$$

## General Carrier Concentrations

Combining charge neutrality with the mass-action law gives:

$$
\boxed{
n_0=\frac{N_D-N_A}{2}
+\sqrt{\left(\frac{N_D-N_A}{2}\right)^2+n_i^2}
}
$$

$$
\boxed{
p_0=\frac{N_A-N_D}{2}
+\sqrt{\left(\frac{N_A-N_D}{2}\right)^2+n_i^2}
}
$$

These equations assume **complete ionization and nondegenerate thermal equilibrium**. They also apply when either $N_D$ or $N_A$ is zero.

> Calculate the majority-carrier concentration first, then use $n_0p_0=n_i^2$ to find the minority concentration.

## Useful Approximations

| Condition | Electron concentration | Hole concentration |
| --- | --- | --- |
| $N_D-N_A\gg n_i$ | $n_0\approx N_D-N_A$ | $p_0=n_i^2/n_0$ |
| $N_A-N_D\gg n_i$ | $n_0=n_i^2/p_0$ | $p_0\approx N_A-N_D$ |
| $N_D=N_A$ | $n_0=n_i$ | $p_0=n_i$ |
| $n_i\gg\lvert N_D-N_A\rvert$ | $n_0\approx n_i$ | $p_0\approx n_i$ |

At high temperature, intrinsic generation can dominate the net doping.

## Carrier Concentrations and Fermi Level

Under the Maxwell–Boltzmann approximation:

$$
n_0=N_C\exp\left(-\frac{E_C-E_F}{k_BT}\right)
$$

$$
p_0=N_V\exp\left(-\frac{E_F-E_V}{k_BT}\right)
$$

At a fixed temperature:

- $E_F$ moves toward $E_C$ → more electrons, fewer holes.
- $E_F$ moves toward $E_V$ → more holes, fewer electrons.

Temperature also changes $n_i$ and the equilibrium Fermi level; doped carrier concentrations do not necessarily increase exponentially throughout every temperature region.

## Fermi Level at Equilibrium

A connected system at thermal equilibrium has a **constant Fermi level with position**:

$$
\boxed{\frac{dE_F}{dx}=0}
$$

When materials with different initial Fermi levels are connected, charge redistributes until their Fermi levels align.

> **Remember:** At equilibrium, $E_F$ is flat across the system, even when the band edges bend.