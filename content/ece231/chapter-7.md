---
title: Chapter 7 — The pn Junction
---

*Neamen §§7.1, 7.2, 7.3.1 and 7.4 · Related lecture [[Module 4]]*

## 7.1 How the depletion region forms

Take an abrupt junction with **p on the left, n on the right** and $x=0$ at the doping step. Electrons diffuse from n to p and holes from p to n. They leave behind fixed negative acceptors on the p-side and positive donors on the n-side.

The exposed ions create an electric field pointing **from n to p**. It drives each carrier species against its diffusion direction. At equilibrium, drift and diffusion cancel separately for electrons and holes, even though the field is nonzero.

## 7.2 Zero applied bias

For nondegenerate material with complete ionization, use the net doping on each side.

$$
V_{bi}=\frac{kT}{q}\ln\left(\frac{N_A N_D}{n_i^2}\right)
$$

The Fermi level is flat at equilibrium. The bands bend by $qV_{bi}$. A voltmeter reads zero because the contact potentials cancel the internal voltage.

### Sketch the four graphs together

| Quantity | Shape from p to n |
| --- | --- |
| Charge $\rho$ | Negative rectangle $-qN_A$ from $-x_p$ to 0, positive rectangle $+qN_D$ from 0 to $x_n$. Zero outside. |
| Field $E$ | Since $dE/dx=\rho/\varepsilon_s$, draw a triangle below the axis. It starts and ends at zero and is most negative at the junction. |
| Potential $\phi$ | Since $d\phi/dx=-E$, draw a rising curve, concave up on p and down on n. Its steepest point is at $x=0$. |
| Bands $E_C,E_i,E_V$ | Electron energy varies as $-q\phi$, so all three bend downward together. |

Equal and opposite charge areas require $N_Ax_p=N_Dx_n$. The **lighter-doped side depletes farther** because it exposes fewer ions per unit length.

$$
x_p=\frac{N_D}{N_A+N_D}W,\qquad
x_n=\frac{N_A}{N_A+N_D}W
$$

## 7.3.1 Reverse bias

Connect p to negative and n to positive. The applied field reinforces the built-in field. Let $V_R\ge 0$ be the reverse voltage magnitude and $U=V_{bi}+V_R$. Set $V_R=0$ for equilibrium.

$$
W=x_p+x_n=\sqrt{\frac{2\varepsilon_s U}{q}
\left(\frac{1}{N_A}+\frac{1}{N_D}\right)}
$$

$$
|E(0)|=\frac{qN_Ax_p}{\varepsilon_s}
=\frac{qN_Dx_n}{\varepsilon_s}
=\frac{2U}{W}
$$

> [!tip] Redraw the graphs at higher reverse bias
> Keep the charge heights and field slopes fixed because doping is unchanged. Widen both rectangles and draw a wider, deeper field triangle. Its area gives $U=\tfrac12 W|E(0)|$. Both width and peak field scale with $\sqrt{U}$.

**Textbook check.** For silicon with $N_A=10^{16}$ and $N_D=10^{15}$ in $\mathrm{cm^{-3}}$, $x_n=10x_p$. Raising $V_R$ from 0 to 5 V increases $W$ from $0.951$ to $2.83\,\mu\mathrm{m}$.

## 7.4 Junction breakdown

Reverse current rises sharply when the junction field becomes strong enough.

| Mechanism | Physical cause |
| --- | --- |
| Zener | Heavy doping narrows the barrier. Electrons tunnel from the p-side valence band into the n-side conduction band. |
| Avalanche | In a wider depletion region, accelerated carriers create electron–hole pairs by impact ionization. The new carriers repeat the process. |

**Avalanche graph (Fig. 7.13).** Moving from p to n, electron current magnitude rises and hole current magnitude falls. Their sum stays constant in steady state. For equal ionization rates, ideal breakdown occurs when $\int_0^W\alpha(x)\,dx=1$.

For a one-sided abrupt junction with $V_B\gg V_{bi}$,

$$
V_B\approx\frac{\varepsilon_s E_{\mathrm{crit}}^2}{2qN_B}
$$

$N_B$ is the lighter side's doping. For a $p^+n$ junction, use $N_B=N_D$ and $W\approx x_n$. Lower doping spreads the voltage over a wider region, so reaching the critical field generally requires **more reverse voltage**.
