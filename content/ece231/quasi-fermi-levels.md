---
title: Quasi-Fermi Levels
---

## Quasi-Fermi Levels

At thermal equilibrium, one Fermi level describes both electrons and holes.

Out of equilibrium, use separate **quasi-Fermi levels**:

$$
\boxed{n=n_i\exp\left(\frac{E_{Fn}-E_{Fi}}{k_BT}\right)}
$$

$$
\boxed{p=n_i\exp\left(\frac{E_{Fi}-E_{Fp}}{k_BT}\right)}
$$

- $E_{Fn}$ describes electron concentration.
- $E_{Fp}$ describes hole concentration.
- These exponential formulas assume nondegenerate carriers.

Rearranging:

$$
E_{Fn}-E_{Fi}=k_BT\ln\left(\frac{n}{n_i}\right)
$$

$$
E_{Fi}-E_{Fp}=k_BT\ln\left(\frac{p}{n_i}\right)
$$

At equilibrium:

$$
E_{Fn}=E_{Fp}=E_F
$$

Multiplying the concentration equations gives:

$$
\boxed{np=n_i^2\exp\left(\frac{E_{Fn}-E_{Fp}}{k_BT}\right)}
$$

> Under illumination, minority-carrier concentration can increase greatly, producing a large shift in its quasi-Fermi level.

## Formation of a pn Junction

A **pn junction** is the boundary between p-type and n-type regions. This doping boundary is the **metallurgical junction**, usually defined as $x=0$.

Applications include diodes, solar cells, LEDs, and photodetectors.

When the regions form a junction:

- Electrons diffuse from **n → p**.
- Holes diffuse from **p → n**.
- Recombination near the junction leaves exposed, fixed ionized dopants.

## Depletion Region

The **depletion region**, or space-charge region, contains few mobile carriers and has net charge from fixed dopants:

| Side | Exposed dopants | Charge |
| --- | --- | --- |
| p-Side | Ionized acceptors | Negative |
| n-Side | Ionized donors | Positive |

The built-in electric field points:

$$
\boxed{\text{n-side}\rightarrow\text{p-side}}
$$

This field drives carrier drift that opposes diffusion.

> At equilibrium, diffusion still occurs, but drift and diffusion currents cancel for each carrier type.

## Equilibrium Band Diagram

At thermal equilibrium:

- $E_F$ is **flat across the entire junction**.
- $E_C$, $E_V$, and $E_{Fi}$ bend through the depletion region.
- For a junction in the same semiconductor, $E_g=E_C-E_V$ remains approximately constant.

With p-type material on the left and n-type on the right, the band edges fall from p to n by an energy of $qV_{bi}$.

## Built-In Potential

The built-in potential is the internal electrostatic potential difference established by charge redistribution:

$$
\boxed{
V_{bi}=\frac{k_BT}{q}
\ln\left(\frac{N_AN_D}{n_i^2}\right)
}
$$

This assumes complete ionization, nondegenerate material, and $N_A,N_D\gg n_i$.

At 300 K:

$$
V_{bi}\approx0.0259
\ln\left(\frac{N_AN_D}{n_i^2}\right)\ \text{V}
$$

- Use the **natural logarithm**.
- Use the same concentration units for $N_A$, $N_D$, and $n_i$.
- $V_{bi}$ is a voltage; $qV_{bi}$ is an energy.

## Junction Analysis Approach

Under the depletion approximation, the region extends from $-x_p$ to $x_n$:

$$
\rho(x)=
\begin{cases}
-qN_A,&-x_p<x<0\\
+qN_D,&0<x<x_n\\
0,&\text{outside the depletion region}
\end{cases}
$$

1. Calculate $V_{bi}$.
2. Use Poisson’s equation to find the electric field:

$$
\frac{dE}{dx}=\frac{\rho(x)}{\varepsilon_s},
\qquad
E(-x_p)=E(x_n)=0
$$

3. Integrate the field to find electrostatic potential:

$$
E=-\frac{d\phi}{dx},
\qquad
\phi(-x_p)=0,\quad \phi(x_n)=V_{bi}
$$

4. Use depletion-region charge balance:

$$
\boxed{N_Ax_p=N_Dx_n}
$$

Thus:

$$
\frac{x_p}{x_n}=\frac{N_D}{N_A},
\qquad
W=x_p+x_n
$$

> **Remember:** The depletion region extends farther into the **more lightly doped side**.