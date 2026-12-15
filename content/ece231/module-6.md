---
title: Module 6 — Nonideal PN Diodes and Metal–Semiconductor Contacts
---

## How traps change diode current

In silicon, defects can create energy levels near midgap. These **traps** let electrons move between bands in two steps. The direction of the net process depends on the carrier concentrations.

- **Reverse bias** ($np<n_i^2$) — The field sweeps carriers out of the depletion region. Traps generate electron–hole pairs, which the field separates before they recombine.
- **Forward bias** ($np>n_i^2$) — Injection supplies both carriers. Traps help electrons recombine with holes, adding to the forward current.

For midgap traps, the reverse current magnitude before breakdown is approximately

$$
|J_R|=J_s+\underbrace{\frac{qn_iW}{2\tau_0}}_{J_{\mathrm{gen}}},
\qquad \tau_0=\frac{\tau_{p0}+\tau_{n0}}{2}.
$$

**Graph check.** Increasing reverse bias widens $W$. More volume generates carriers, so reverse current magnitude rises gradually even before breakdown.

## Reading the forward $\ln I$ vs. $V_a$ graph

With $V_T=kT/q$, the ideality factor $\eta$ sets the slope where $I\propto e^{V_a/(\eta V_T)}$.

| Forward bias | Dominant process | Slope |
| --- | --- | --- |
| Low | Depletion-region recombination | $1/(2V_T)$ |
| Moderate | Minority carrier diffusion | $1/V_T$ |
| High injection | Both carrier densities rise together | $1/(2V_T)$ |

**Why does the slope halve again?** At high injection, $n\approx p$ and $np=n_i^2e^{V_a/V_T}$. Taking the square root gives $n\approx p\approx n_i e^{V_a/(2V_T)}$. The low- and high-bias slopes match for different physical reasons.

## Ideal metal contacts on n-type material

Compare the metal work function $\phi_m$ with the semiconductor work function $\phi_s$. Read band bending from the semiconductor bulk toward the metal.

| Contact | At equilibrium | I–V shape |
| --- | --- | --- |
| Schottky, $\phi_m>\phi_s$ | Electrons leave the semiconductor, exposing positive donors. Bands bend upward. | Rectifying |
| Ohmic, $\phi_m<\phi_s$ | Electrons accumulate near the surface. Bands bend downward. | Approximately linear in both directions |

### Schottky bias

At equilibrium, equal electron fluxes cancel. Making the metal positive lowers the barrier for electrons leaving the semiconductor. More electrons cross into the metal by thermionic emission.

$$
W=\sqrt{\frac{2\varepsilon_s(V_{bi}-V_a)}{qN_D}},
\qquad J=J_0\left(e^{V_a/V_T}-1\right).
$$

> [!tip] Band diagram check
> Forward bias reduces band bending and narrows $W$. Reverse bias does the opposite and $J$ approaches $-J_0$. The ideal metal-to-semiconductor barrier stays fixed while the semiconductor-side barrier changes by $-qV_a$.
