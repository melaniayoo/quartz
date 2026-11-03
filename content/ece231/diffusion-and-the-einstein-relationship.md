---
title: Diffusion and the Einstein Relationship
---

## Resistivity and Resistance

For a uniform slab of length $L$ and cross-sectional area $A$:

$$
J=\sigma E=\sigma\frac{V}{L}=\frac{I}{A}
$$

Using $V=IR$:

$$
\boxed{R=\rho\frac{L}{A}},
\qquad
\boxed{\rho=\frac{1}{\sigma}}
$$

- Longer material → higher resistance.
- Larger cross-sectional area → lower resistance.
- **Resistivity** is a material property; **resistance** also depends on geometry.

| Quantity | Common semiconductor units |
| --- | --- |
| Resistance $R$ | $\Omega$ |
| Resistivity $\rho$ | $\Omega\cdot\text{cm}$ |
| Conductivity $\sigma$ | $(\Omega\cdot\text{cm})^{-1}$ |

## Carrier Diffusion

**Diffusion** is net carrier movement from high concentration to low concentration.

Fick’s first law gives the carrier flux:

$$
\boxed{\Phi_n=-D_n\frac{dn}{dx}},
\qquad
\boxed{\Phi_p=-D_p\frac{dp}{dx}}
$$

- $\Phi$: number of carriers crossing unit area per second.
- $D_n,D_p$: diffusion coefficients, in $\text{cm}^2/\text{s}$.
- The negative sign means carriers move **opposite to the concentration gradient**.

## Diffusion Current Density

Current density equals **carrier flux × carrier charge**:

$$
\boxed{J_{n,\mathrm{diff}}=qD_n\frac{dn}{dx}}
$$

$$
\boxed{J_{p,\mathrm{diff}}=-qD_p\frac{dp}{dx}}
$$

Here, $q$ is the positive elementary charge.

| Carrier | Diffusion motion | Conventional diffusion current |
| --- | --- | --- |
| Electrons | High $n$ → low $n$ | Opposite to electron motion |
| Holes | High $p$ → low $p$ | Same as hole motion |

> **Remember:** Electron diffusion current has a positive gradient term; hole diffusion current has a negative gradient term.

## Total Drift and Diffusion Current

Drift is caused by an **electric field**; diffusion is caused by a **concentration gradient**.

$$
J_n=qn\mu_nE+qD_n\frac{dn}{dx}
$$

$$
J_p=qp\mu_pE-qD_p\frac{dp}{dx}
$$

Therefore:

$$
\boxed{
J_{\mathrm{total}}
=q(n\mu_n+p\mu_p)E
+qD_n\frac{dn}{dx}
-qD_p\frac{dp}{dx}
}
$$

## Nonuniform Doping at Equilibrium

A spatially varying dopant concentration produces a carrier concentration gradient.

For n-type material with donor concentration decreasing in the $+x$ direction:

1. Electrons diffuse toward $+x$, from high to low concentration.
2. Charge redistribution creates a built-in electric field toward $+x$.
3. Electrons drift toward $-x$, opposing diffusion.
4. At thermal equilibrium, drift and diffusion currents cancel:

$$
\boxed{J_n=0,\qquad J_p=0}
$$

The **Fermi level remains flat**, while the band edges bend with position.

For a uniform material, with band energies expressed in joules:

$$
E=\frac{1}{q}\frac{dE_C}{dx}
=\frac{1}{q}\frac{dE_{Fi}}{dx}
$$

> Zero net current does not require zero electric field or zero concentration gradient.

## Einstein Relationship

For nondegenerate carriers, diffusion coefficient and mobility are related:

$$
\boxed{
\frac{D_n}{\mu_n}
=\frac{D_p}{\mu_p}
=\frac{k_BT}{q}
}
$$

At 300 K:

$$
\frac{k_BT}{q}\approx0.0259\ \text{V}
$$

Thus:

$$
D_n\approx0.0259\mu_n,
\qquad
D_p\approx0.0259\mu_p
$$

Using mobility in $\text{cm}^2/(\text{V}\cdot\text{s})$ gives diffusion coefficient in $\text{cm}^2/\text{s}$.

> **Remember:** Mobility describes response to an electric field; diffusion coefficient describes response to a concentration gradient.