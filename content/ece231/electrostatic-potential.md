---
title: Electrostatic Potential
---

## Potential from the Electric Field

The electrostatic potential $\phi(x)$ is found by integrating the electric field:

$$
\boxed{E=-\frac{d\phi}{dx}},
\qquad
\phi(x)=-\int E(x)\,dx
$$

For an abrupt pn junction, take the p-side on the left and choose:

$$
\phi(-x_p)=0,\qquad \phi(x_n)=V_{bi}
$$

## Potential in the Depletion Region

### p-Side: $-x_p\le x\le0$

Using $E(x)=-qN_A(x+x_p)/\varepsilon_s$:

$$
\boxed{\phi(x)=\frac{qN_A}{2\varepsilon_s}(x+x_p)^2}
$$

### n-Side: $0\le x\le x_n$

Integrate the n-side field and require continuity at $x=0$:

$$
\boxed{
\phi(x)=
\frac{qN_D}{\varepsilon_s}
\left(xx_n-\frac{x^2}{2}\right)
+\frac{qN_Ax_p^2}{2\varepsilon_s}
}
$$

Equivalently:

$$
\boxed{
\phi(x)=V_{bi}
-\frac{qN_D}{2\varepsilon_s}(x_n-x)^2
}
$$

## Shape of the Potential and Bands

- Potential is **quadratic on each side** of the depletion region.
- It increases smoothly from $0$ on the p-side to $V_{bi}$ on the n-side.
- Outside the depletion region, $E\approx0$, so potential is approximately constant.

Electron potential energy is:

$$
U=-q\phi
$$

Therefore, as electrostatic potential rises, the electron band energies **fall**.

> **Remember:** The potential and electron-energy band diagram bend in opposite vertical directions.

## Built-In Potential and Depletion Widths

Evaluating the potential difference across the junction:

$$
\boxed{
V_{bi}=\frac{q}{2\varepsilon_s}
\left(N_Ax_p^2+N_Dx_n^2\right)
}
$$

Together with charge balance:

$$
\boxed{N_Ax_p=N_Dx_n}
$$

this gives:

$$
\boxed{
x_n=
\sqrt{
\frac{2\varepsilon_sV_{bi}}{q}
\frac{N_A}{N_D(N_A+N_D)}
}
}
$$

$$
\boxed{
x_p=
\sqrt{
\frac{2\varepsilon_sV_{bi}}{q}
\frac{N_D}{N_A(N_A+N_D)}
}
}
$$

The total depletion width is:

$$
\boxed{
W=x_n+x_p
=
\sqrt{
\frac{2\varepsilon_sV_{bi}}{q}
\left(\frac{1}{N_A}+\frac{1}{N_D}\right)
}
}
$$

Alternatively, calculate $W$ first, then:

$$
x_n=\frac{N_A}{N_A+N_D}W,
\qquad
x_p=\frac{N_D}{N_A+N_D}W
$$

These formulas assume an abrupt junction at equilibrium, complete ionization, and the depletion approximation.

> **Exam approach:** Calculate $V_{bi}$ → calculate $W$ → split it into $x_n$ and $x_p$. The depletion region extends farther into the **more lightly doped side**.