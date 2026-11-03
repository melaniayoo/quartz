---
title: Electric Field in pn Junction
---

## Poisson’s Equation

Gauss’s law relates electric flux through a closed surface to enclosed charge:

$$
\oint \mathbf E\cdot d\mathbf A=\frac{Q_{\mathrm{enc}}}{\varepsilon_s}
$$

For a one-dimensional system with constant permittivity:

$$
\boxed{\frac{dE}{dx}=\frac{\rho(x)}{\varepsilon_s}}
$$

Since $E=-dV/dx$:

$$
\boxed{\frac{d^2V}{dx^2}=-\frac{\rho(x)}{\varepsilon_s}}
$$

- $\rho(x)$: net charge density, not resistivity.
- $\varepsilon_s$: semiconductor permittivity.
- Charge density determines the **slope of the electric field**.

## Charge in the Depletion Region

Consider an abrupt junction with p-type material on the left, n-type on the right, and the junction at $x=0$.

Under the depletion approximation:

$$
\rho(x)=
\begin{cases}
-qN_A,&-x_p<x<0\\
+qN_D,&0<x<x_n\\
0,&\text{outside}
\end{cases}
$$

The fixed charges are negative acceptor ions on the p-side and positive donor ions on the n-side.

Boundary conditions:

$$
E(-x_p)=E(x_n)=0
$$

## Electric Field on the p-Side

Integrating Poisson’s equation:

$$
\frac{dE}{dx}=-\frac{qN_A}{\varepsilon_s}
$$

$$
E(x)=-\frac{qN_A}{\varepsilon_s}x+C_1
$$

Using $E(-x_p)=0$:

$$
\boxed{
E(x)=-\frac{qN_A}{\varepsilon_s}(x+x_p),
\qquad -x_p\le x\le0
}
$$

## Electric Field on the n-Side

Similarly:

$$
\frac{dE}{dx}=\frac{qN_D}{\varepsilon_s}
$$

Using $E(x_n)=0$:

$$
\boxed{
E(x)=\frac{qN_D}{\varepsilon_s}(x-x_n),
\qquad 0\le x\le x_n
}
$$

## Field Shape and Maximum Magnitude

The electric-field graph is triangular and lies below the $x$-axis:

- Zero at both depletion edges.
- Most negative at $x=0$.
- Points from **n → p**, along $-x$.

Continuity of the field at $x=0$ requires:

$$
E(0)=-\frac{qN_Ax_p}{\varepsilon_s}
=-\frac{qN_Dx_n}{\varepsilon_s}
$$

Therefore:

$$
\boxed{N_Ax_p=N_Dx_n}
$$

The **maximum field magnitude** is:

$$
\boxed{
|E|_{\max}
=\frac{qN_Ax_p}{\varepsilon_s}
=\frac{qN_Dx_n}{\varepsilon_s}
}
$$

> **Remember:** $E(0)$ is negative for this coordinate choice; the maximum field **magnitude** is positive.

## Units

Use consistent length units. For calculations in centimetres:

- $N_A,N_D$: $\text{cm}^{-3}$
- $x_p,x_n$: cm
- $\varepsilon_s$: F/cm
- $E$: V/cm

> **Solving approach:** Write $\rho(x)$ → integrate separately on each side → apply the zero-field boundary conditions → match the field at the junction.