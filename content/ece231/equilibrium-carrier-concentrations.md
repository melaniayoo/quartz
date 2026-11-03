---
title: Equilibrium Carrier Concentrations
---

## Electron and Hole Concentrations

At thermal equilibrium, carrier concentrations are found by integrating **DOS × occupation probability**:

$$
n_0=\int_{E_C}^{\infty}g_c(E)f(E)\,dE
$$

$$
p_0=\int_{-\infty}^{E_V}g_v(E)[1-f(E)]\,dE
$$

The subscript **0** denotes thermal equilibrium.

## Maxwell–Boltzmann Results

When the Fermi level is sufficiently far from the relevant band edge:

| Carrier | Approximation condition | Concentration |
| --- | --- | --- |
| Electrons | $E_C-E_F\gtrsim3k_BT$ | $n_0=N_C\exp\left(-\frac{E_C-E_F}{k_BT}\right)$ |
| Holes | $E_F-E_V\gtrsim3k_BT$ | $p_0=N_V\exp\left(-\frac{E_F-E_V}{k_BT}\right)$ |

- $E_F$ closer to $E_C$ → **more electrons**.
- $E_F$ closer to $E_V$ → **more holes**.

## Effective Density of States

$N_C$ and $N_V$ summarize the distributed band states as an equivalent concentration at the corresponding band edge, under the Maxwell–Boltzmann approximation.

$$
N_C=2\left(\frac{2\pi m_n^*k_BT}{h^2}\right)^{3/2}
$$

$$
N_V=2\left(\frac{2\pi m_p^*k_BT}{h^2}\right)^{3/2}
$$

Here, $m_n^*$ and $m_p^*$ are **DOS effective masses**.

- $N_C,N_V$ have concentration units, such as $\text{cm}^{-3}$.
- They are effective quantities; the actual states remain spread throughout the bands.
- For constant effective mass:

$$
N_C,N_V\propto T^{3/2}
$$

Thus, values given at temperature $T_1$ can be scaled:

$$
N_{C,V}(T_2)=N_{C,V}(T_1)
\left(\frac{T_2}{T_1}\right)^{3/2}
$$

> **Remember:** Electron concentration depends on $E_C-E_F$; hole concentration depends on $E_F-E_V$. Both appear with a negative sign in the exponential.