---
title: Cauchy-Goursat Theorem and Deformation of Paths
---

## Fundamental Theorem of Complex Integration

If $F'(z)=f(z)$ on a domain containing the contour $C$,
then

$$
\boxed{
\int_C f(z)\,dz=F(z_2)-F(z_1)
}
$$

The integral depends only on the endpoints, not the path.

Analytic functions on simply connected domains have
antiderivatives and are path independent.

### Analogy to Vector Calculus

| Vector Calculus | Complex Analysis |
|---|---|
| Conservative field | Analytic function on a simply connected domain |
| Scalar potential | Antiderivative |
| $\int_C\mathbf F\cdot d\mathbf x$ | $\int_C f(z)\,dz$ |

## Cauchy-Goursat Theorem

If $f(z)$ is analytic everywhere on and inside a simple
closed contour $C$, then

$$
\boxed{\oint_C f(z)\,dz=0}
$$

### Conditions

- $C$ is a simple closed contour.
- $f(z)$ is analytic on $C$.
- $f(z)$ is analytic everywhere inside $C$.
- No singularities or branch cuts within the enclosed region.

### Proof Using Green's Theorem

Let $f(z)=u+iv$ and $dz=dx+i\,dy$.

$$
\oint_C f(z)\,dz
=
\oint_C(u\,dx-v\,dy)
+i\oint_C(v\,dx+u\,dy)
$$

Apply Green's theorem for CCW orientation:

$$
\begin{aligned}
\oint_C f(z)\,dz
={}&\iint_D(-v_x-u_y)\,dA\\
&+i\iint_D(u_x-v_y)\,dA
\end{aligned}
$$

By the Cauchy-Riemann equations:

$$
u_x=v_y,\qquad u_y=-v_x
$$

Both integrands are zero.

$$
\therefore\oint_C f(z)\,dz=0
$$

## Determining Whether an Integral Is Zero

| Integral | Contour | Result |
|---|---|---|
| $\oint_C z^2\,dz$ | $\lvert z\rvert=1$ | Zero |
| $\oint_C\frac1z\,dz$ | $\lvert z-2i\rvert=1$ | Zero |
| $\oint_C\frac1{z-z_0}\,dz$ | $\lvert z-z_0\rvert=b$ | Nonzero |

Explanation:

- $z^2$ is entire.
- $1/z$ has a singularity at $z=0$, outside the second contour.
- $1/(z-z_0)$ has a singularity at $z=z_0$, inside the third contour.

> [!important]
> A singularity outside the contour does not prevent
> application of Cauchy-Goursat.
>
> A singularity inside the contour means the theorem
> cannot be applied directly. It does not automatically
> mean that the integral is nonzero.

## Parameterizing Circles

### Circle Centered at the Origin

$$
\lvert z\rvert=b
$$

$$
\boxed{z=be^{i\theta},\quad 0\leq\theta\leq2\pi}
$$

$$
dz=ibe^{i\theta}\,d\theta
$$

### Circle Centered at $z_0$

$$
\lvert z-z_0\rvert=b
$$

$$
\boxed{z=z_0+be^{i\theta},\quad 0\leq\theta\leq2\pi}
$$

$$
dz=ibe^{i\theta}\,d\theta
$$

Both parameterizations have CCW orientation.

For CW orientation, use $e^{-i\theta}$ instead.

## Important Contour Integral

Evaluate

$$
\oint_C\frac1{z-z_0}\,dz
$$

where $C:\lvert z-z_0\rvert=b$ is CCW.

Parameterize:

$$
z-z_0=be^{i\theta}
$$

$$
dz=ibe^{i\theta}\,d\theta
$$

Substitute:

$$
\begin{aligned}
\oint_C\frac1{z-z_0}\,dz
&=\int_0^{2\pi}
\frac{ibe^{i\theta}}{be^{i\theta}}\,d\theta\\
&=i\int_0^{2\pi}d\theta\\
&=2\pi i
\end{aligned}
$$

$$
\boxed{\oint_C\frac1{z-z_0}\,dz=2\pi i}
$$

The result is independent of the circle's radius.

## Example: Integrating the Complex Conjugate

Evaluate

$$
\oint_C\bar z\,dz,\qquad C:\lvert z\rvert=b
$$

Since $\bar z$ is not analytic, Cauchy-Goursat
cannot be used.

Parameterize the CCW circle:

$$
z=be^{i\theta}
$$

$$
\bar z=be^{-i\theta},\qquad
dz=ibe^{i\theta}\,d\theta
$$

Therefore,

$$
\begin{aligned}
\oint_C\bar z\,dz
&=\int_0^{2\pi}
(be^{-i\theta})(ibe^{i\theta})\,d\theta\\
&=ib^2\int_0^{2\pi}d\theta
\end{aligned}
$$

$$
\boxed{\oint_C\bar z\,dz=2\pi ib^2}
$$

## Principle of Deformation of Paths

Let $C_1$ and $C_2$ be nested simple closed contours
with the same CCW orientation.

If $f(z)$ is analytic on both contours and throughout
the region between them, then

$$
\boxed{
\oint_{C_1}f(z)\,dz
=
\oint_{C_2}f(z)\,dz
}
$$

The function does not need to be analytic inside
the inner contour.

### Interpretation

A contour can be continuously deformed without changing
the integral, provided no singularities or other
nonanalytic points are crossed.

### Proof Idea

Connect the inner and outer contours using two
oppositely oriented paths $L_1,L_2$.

The combined contour encloses no singularities
in the region between the curves.

By Cauchy-Goursat:

$$
\int_{C_1}f\,dz+\int_{L_1}f\,dz
+\int_{-C_2}f\,dz+\int_{L_2}f\,dz=0
$$

As $L_1$ and $L_2$ coincide, their integrals cancel:

$$
\oint_{C_1}f\,dz-\oint_{C_2}f\,dz=0
$$

Hence,

$$
\oint_{C_1}f\,dz=\oint_{C_2}f\,dz
$$

## Application of Path Deformation

For any simple closed contour $C$:

$$
\boxed{
\oint_C\frac{1}{z-z_0}\,dz
=
\begin{cases}
2\pi i & z_0\text{ inside, CCW}\\
-2\pi i & z_0\text{ inside, CW}\\
0 & z_0\text{ outside}
\end{cases}
}
$$

If $z_0$ lies directly on $C$, the ordinary contour
integral is undefined.

## Choosing an Integration Method

| Situation | Method |
|---|---|
| Antiderivative exists | Evaluate endpoints |
| Closed contour, analytic on and inside | Cauchy-Goursat: zero |
| Complicated contour enclosing a singularity | Deformation of paths, if applicable |
| Circular contour | Polar parameterization |
| Nonanalytic function such as $\bar z$ | Direct parameterization |

> [!important] Exam Tips
> - Always identify singularities before integrating.
> - Check whether each singularity is inside, outside,
>   or on the contour.
> - Analytic on the contour alone is not sufficient
>   for Cauchy-Goursat.
> - CCW is positive orientation.
> - CW reverses the sign of the integral.
> - Deforming a contour cannot cross a singularity.
> - Zero contour integral does not necessarily imply
>   that the function is analytic.