---
title: Continuity Equation
---

## Continuity Equation

The continuity equation describes how carrier concentration changes due to **transport, generation, and recombination**:

$$
\text{Rate of accumulation}
=
\text{Net inflow}
+\text{Generation}
-\text{Recombination}
$$

In one dimension:

$$
\frac{\partial n}{\partial t}
=\frac{1}{q}\frac{\partial J_n}{\partial x}
+g'-\frac{\delta n}{\tau_n}
$$

$$
\frac{\partial p}{\partial t}
=-\frac{1}{q}\frac{\partial J_p}{\partial x}
+g'-\frac{\delta p}{\tau_p}
$$

The current-gradient signs differ because electrons and holes have opposite charges.

## Minority-Carrier Transport Equations

For uniform doping, a spatially constant electric field, and constant transport parameters under low-level injection:

### Electrons in p-Type Material

$$
\boxed{
\frac{\partial\delta n}{\partial t}
=
D_n\frac{\partial^2\delta n}{\partial x^2}
+\mu_nE\frac{\partial\delta n}{\partial x}
-\frac{\delta n}{\tau_n}
+g'
}
$$

### Holes in n-Type Material

$$
\boxed{
\frac{\partial\delta p}{\partial t}
=
D_p\frac{\partial^2\delta p}{\partial x^2}
-\mu_pE\frac{\partial\delta p}{\partial x}
-\frac{\delta p}{\tau_p}
+g'
}
$$

| Term | Meaning |
| --- | --- |
| $\partial\delta/\partial t$ | Change in excess concentration with time |
| $D\,\partial^2\delta/\partial x^2$ | Diffusion |
| $\pm\mu E\,\partial\delta/\partial x$ | Drift |
| $-\delta/\tau$ | Loss through net recombination |
| $g'$ | External generation |


## Ambipolar Transport

Excess electrons and holes tend to move together because charge separation creates an internal electric field that couples their motion.

Under low-level injection, their effective transport is approximately governed by the **minority-carrier parameters**.

The simplifying assumptions are:

- Excess concentration is much smaller than the equilibrium majority concentration.
- Approximate charge neutrality: $\delta n\approx\delta p$.
- Pair generation gives equal electron and hole generation rates.
- Minority-carrier lifetime is approximately constant.

| Material | Minority carriers | Parameters to use |
| --- | --- | --- |
| p-Type | Electrons | $D_n,\mu_n,\tau_n$ |
| n-Type | Holes | $D_p,\mu_p,\tau_p$ |

## Example: Uniform Illumination Turned Off

An n-type sample is uniformly illuminated, then the light is switched off at $t=0$.

Assuming uniform doping, no electric field, and negligible surface effects:

- Uniform excess concentration → spatial derivatives are zero.
- Light switched off → $g'=0$.
- Holes are the minority carriers → use $\tau_p$.

The continuity equation reduces to:

$$
\frac{d\delta p}{dt}=-\frac{\delta p}{\tau_p}
$$

Therefore:

$$
\boxed{\delta p(t)=\delta p(0)e^{-t/\tau_p}}
$$

Since excess carriers occur in pairs:

$$
\delta n(t)=\delta p(t)
$$

The total hole concentration approaches its equilibrium value:

$$
\boxed{p(t)=p_0+\delta p(0)e^{-t/\tau_p}}
$$

> **Exam approach:** Identify the minority carrier, write its continuity equation, then remove terms using the stated conditions.