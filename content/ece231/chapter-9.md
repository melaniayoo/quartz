---
title: Chapter 9 — Metal–Semiconductor Junctions
---

*Neamen §§9.1.1–9.1.2, 9.2.1 *

## 9.1.1 Schottky contact on n-type material

Before contact, align the vacuum levels. The work function $q\phi$ measures the energy from $E_F$ to vacuum. Electron affinity $q\chi$ measures it from $E_C$ to vacuum.

When $\phi_m>\phi_s$, electrons leave the semiconductor for the metal until $E_F$ is flat. Positive donors remain exposed. Draw the semiconductor bands bending **up toward the metal** as the surface loses electrons (Fig. 9.1).

### Two heights on the same band diagram

| Quantity | Measure up to the interface $E_C$ from… | Effect of bias |
| --- | --- | --- |
| Schottky barrier $q\phi_{B0}$ | Metal Fermi level | Fixed for an ideal contact |
| Semiconductor barrier $q(V_{bi}-V_a)$ | Bulk semiconductor $E_C$ | Changes with applied voltage |

For a nondegenerate, fully ionized n-type semiconductor at equilibrium,

$$
\phi_{B0}=\phi_m-\chi,\qquad
\phi_n=\frac{E_C-E_F}{q}\bigg|_{\rm bulk}
=\frac{kT}{q}\ln\left(\frac{N_C}{N_D}\right)
$$

$$
V_{bi}=\phi_{B0}-\phi_n=\phi_m-\phi_s.
$$

**Example 9.1.** For tungsten on n-Si, $\phi_{B0}=4.55-4.01=0.54$ V. Subtracting $\phi_n=0.206$ V gives $V_{bi}=0.334$ V.

- **Forward bias** — Positive metal lowers the semiconductor barrier and narrows depletion. Majority electrons cross into the metal. Conventional current flows from metal to semiconductor.
- **Reverse bias** — Negative metal raises the barrier to $q(V_{bi}+V_R)$ and widens depletion. Only a small reverse current flows before breakdown.

## 9.1.2 Field, width and capacitance

Put the metal at $x<0$ and the depleted n-region at $0<x<W$. Positive donors give $\rho=qN_D$. The field points toward the negative metal surface, just as in a one-sided $p^+n$ junction.

$$
E(x)=-\frac{qN_D}{\varepsilon_s}(W-x),\qquad
W=\sqrt{\frac{2\varepsilon_s(V_{bi}+V_R)}{qN_D}}
$$

Sketch a straight line from the most negative field at $x=0$ to zero at $W$. More reverse bias makes the triangle wider and deeper while its slope stays fixed. Capacitance per unit area falls as the depletion region widens.

$$
C'=\frac{\varepsilon_s}{W},\qquad
\frac{1}{(C')^2}=\frac{2(V_{bi}+V_R)}{q\varepsilon_sN_D}
$$

> [!tip] Read Fig. 9.3
> Plot $1/(C')^2$ against $V_R$. The extrapolated x-intercept is $-V_{bi}$. From slope $m$, find $N_D=2/(q\varepsilon_s m)$. Then calculate $\phi_n$ and add it to $V_{bi}$ to recover the barrier height. Check the separate vertical scales for Si and GaAs before comparing slopes.

## 9.2.1 Ideal ohmic contacts

An ohmic contact lets majority carriers flow easily in either direction. Its I–V curve is approximately linear near zero. Read band bending from the bulk **toward the interface**.

| Semiconductor | Ideal ohmic condition | What accumulates? | Bands |
| --- | --- | --- | --- |
| n-type | $\phi_m<\phi_s$ | Electrons enter from the metal | Bend down |
| p-type | $\phi_m>\phi_s$ | Electrons leave for the metal, leaving holes | Bend up |

**Sketch check.** Upward bending brings $E_V$ closer to $E_F$, increasing the hole density. The same bending depletes electrons on n-type material. This explains why the work-function rule reverses. Real interface states can change the band bending, so work functions alone cannot guarantee an ohmic contact.
