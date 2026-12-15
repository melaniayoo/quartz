---
title: Module 5 — Minority Carrier Injection and the Ideal Diode
---

## Why forward current rises exponentially

Forward bias lowers the junction barrier. More electrons cross into the p-side and more holes cross into the n-side. They become **minority carriers**, diffuse away from the junction and gradually recombine.

Let $V_T=kT/q$ and $F=e^{V_a/V_T}-1$. For low-level injection in long neutral regions, measure $d$ **outward from each depletion edge**.

| Minority carrier | Equilibrium density | Excess density at distance $d$ |
| --- | --- | --- |
| Electrons on p-side | $n_{p0}=n_i^2/N_A$ | $\delta n_p=n_{p0}F e^{-d/L_n}$ |
| Holes on n-side | $p_{n0}=n_i^2/N_D$ | $\delta p_n=p_{n0}F e^{-d/L_p}$ |

**Sketch the profile.** In forward bias, excess density peaks at each edge and falls to $1/e$ of its peak after one diffusion length. Far away, excess density approaches zero while total minority density returns to equilibrium.

## From graph slopes to current

With p on the left and n on the right, the electron profile slopes up toward the junction and the hole profile slopes down away from it.

$$
J_n(-x_p)=qD_n\left.\frac{dn_p}{dx}\right|_{-x_p},
\qquad
J_p(x_n)=-qD_p\left.\frac{dp_n}{dx}\right|_{x_n}
$$

Both give **positive conventional current** in forward bias. With negligible recombination in the depletion region, each current stays constant across it, so we can add their values at opposite edges.

$$
J=J_n(-x_p)+J_p(x_n)=J_s\left(e^{V_a/V_T}-1\right)
$$

$$
J_s=q\left(\frac{D_n n_{p0}}{L_n}+\frac{D_p p_{n0}}{L_p}\right),
\qquad I=AJ
$$

## Graph checks

- **Current vs. position** — Draw $J_n+J_p$ as a horizontal line. As minority carriers recombine away from the junction, their current falls and majority carriers carry the balance.
- **Current vs. voltage** — $I=0$ at zero bias. Forward current grows exponentially. For $V_a\ll -V_T$ before breakdown, $I\approx -AJ_s$.

> [!question] What changes if forward bias increases at fixed temperature?
> The edge concentrations rise and the slopes steepen, increasing diffusion current. The diffusion lengths stay the same if diffusivities and lifetimes are unchanged.
