---
title: Module 4 — PN Junctions Under Bias
---

## Bias and the I–V curve

The applied voltage $V_a=V_p-V_n$ changes the energy barrier to $q(V_{bi}-V_a)$. Lowering the barrier lets more majority carriers diffuse across the junction.

| Bias | Band bending and depletion width | Current |
| --- | --- | --- |
| Zero | Built-in barrier remains | Drift and diffusion cancel |
| Forward ($V_a>0$) | Less bending, narrower region | Majority carriers cross and become minority carriers on the other side. Current rises exponentially in the ideal diode. |
| Reverse ($V_a=-V_R<0$) | More bending, wider region | The field sweeps minority carriers across. Reverse current stays small until breakdown. |

## Sketching an abrupt junction

Under the depletion approximation,

$$
W=x_p+x_n=\sqrt{\frac{2\varepsilon_s}{q}(V_{bi}-V_a)
\left(\frac{1}{N_A}+\frac{1}{N_D}\right)}
$$

- **Charge density** — Draw $-qN_A$ on the p-side and $+qN_D$ on the n-side. Equal and opposite areas give $N_Ax_p=N_Dx_n$, so the lightly doped side extends farther.
- **Electric field** — With p on the left, draw a triangle below the axis. The field points from n to p and peaks in magnitude at the junction.
- **Potential** — The area under the field magnitude gives $\tfrac12 W|E_{\max}|=V_{bi}-V_a$. Increasing reverse bias makes the triangle wider and deeper. Its slopes stay fixed because $dE/dx=\rho/\varepsilon_s$.

## Reading a capacitance plot

Reverse bias widens the gap between mobile carriers, so depletion capacitance per unit area falls as $C'=\varepsilon_s/W$.

For a one-sided $p^+n$ junction, $N_A\gg N_D$, so almost all depletion occurs on the n-side.

$$
W\approx x_n\approx\sqrt{\frac{2\varepsilon_s(V_{bi}+V_R)}{qN_D}},
\qquad
\frac{1}{(C')^2}=\frac{2(V_{bi}+V_R)}{q\varepsilon_s N_D}
$$

> [!tip] Graph check
> Plot $1/(C')^2$ against positive reverse voltage $V_R$. The extrapolated x-intercept is $-V_{bi}$. A steeper slope means **lower** $N_D$.

## Reverse breakdown

- **Avalanche** — Light doping gives a wide depletion region. Accelerated carriers create electron–hole pairs by impact ionization, multiplying the current.
- **Zener** — Heavy doping gives a narrow barrier. Electrons tunnel from the p-side valence band into the n-side conduction band.
