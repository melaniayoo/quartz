---
title: Applications of the Residue Theorem
---

## Residue Theorem Review

For a simple closed CCW contour $C$:

$$
\boxed{
\oint_C f(z)\,dz
=2\pi i\sum_{z_k\text{ inside }C}
\operatorname{Res}_{z=z_k}f(z)
}
$$

Only singularities inside the contour contribute.

See [[Singularities and Residue Theorem]].

### Example 1: Different Contours

$$
f(z)=\frac{e^z}{z(z-1)}
$$

Simple poles: $z=0,1$.

$$
\operatorname{Res}_{z=0}f(z)
=\lim_{z\to0}\frac{e^z}{z-1}=-1
$$

$$
\operatorname{Res}_{z=1}f(z)
=\lim_{z\to1}\frac{e^z}{z}=e
$$

| Contour | Enclosed poles | Integral |
|---|---|---|
| $\lvert z-3\rvert=1$ | None | $0$ |
| $\lvert z\rvert=1/2$ | $0$ | $-2\pi i$ |
| $\lvert z\rvert=2$ | $0,1$ | $2\pi i(e-1)$ |

### Example 2: Multiple Simple Poles

$$
\oint_C\frac{z+1}{z^2+9}\,dz,
\qquad C:\lvert z\rvert=4
$$

Both poles $z=\pm3i$ lie inside $C$.

Using the quotient shortcut:

$$
\operatorname{Res}_{z=3i}f(z)
=\frac12-\frac{i}{6}
$$

$$
\operatorname{Res}_{z=-3i}f(z)
=\frac12+\frac{i}{6}
$$

Therefore,

$$
\boxed{
\oint_C f(z)\,dz=2\pi i
}
$$

## Residues at Essential Singularities

For essential singularities, use the Laurent series
and extract the coefficient of $(z-z_0)^{-1}$.

### Example

$$
f(z)=\frac{e^{\pi/z}}{(z-1)^2},
\qquad C:\lvert z\rvert=2
$$

Singularities:

- $z=0$: essential singularity.
- $z=1$: second-order pole.

Both lie inside $C$.

### Residue at $z=1$

Using the higher-order pole formula:

$$
\begin{aligned}
\operatorname{Res}_{z=1}f(z)
&=\lim_{z\to1}\frac{d}{dz}e^{\pi/z}\\
&=\lim_{z\to1}-\frac{\pi}{z^2}e^{\pi/z}\\
&=-\pi e^\pi
\end{aligned}
$$

### Residue at $z=0$

Expand both factors:

$$
e^{\pi/z}
=1+\frac{\pi}{z}
+\frac{\pi^2}{2!z^2}
+\frac{\pi^3}{3!z^3}+\cdots
$$

Differentiate the geometric series:

$$
\frac1{(1-z)^2}
=\sum_{n=1}^{\infty}nz^{n-1}
$$

$$
=1+2z+3z^2+4z^3+\cdots
$$

Extract only the terms producing $1/z$:

$$
\operatorname{Res}_{z=0}f(z)
=\pi+\pi^2+\frac{\pi^3}{2!}
+\frac{\pi^4}{3!}+\cdots
$$

$$
=\pi\left(1+\pi+\frac{\pi^2}{2!}+\cdots\right)
$$

$$
\boxed{\operatorname{Res}_{z=0}f(z)=\pi e^\pi}
$$

Therefore,

$$
\oint_C f(z)\,dz
=2\pi i(\pi e^\pi-\pi e^\pi)
$$

$$
\boxed{\oint_C f(z)\,dz=0}
$$

> [!important]
> Singularities inside a contour do not necessarily
> imply a nonzero integral. Their residues may cancel.

## Contours with Many Poles

### Example: Cotangent

$$
\oint_C\cot z\,dz,
\qquad C:\lvert z\rvert=
\left(N+\frac12\right)\pi
$$

where $N=0,1,2,\ldots$.

Since

$$
\cot z=\frac{\cos z}{\sin z}
$$

the simple poles are

$$
z=n\pi,\qquad n\in\mathbb Z
$$

Using the quotient shortcut:

$$
\operatorname{Res}_{z=n\pi}\cot z
=\frac{\cos(n\pi)}{\cos(n\pi)}=1
$$

The enclosed poles are

$$
-N\pi,\ldots,-\pi,0,\pi,\ldots,N\pi
$$

Total number of poles:

$$
2N+1
$$

Therefore,

$$
\boxed{
\oint_C\cot z\,dz=2\pi i(2N+1)
}
$$

## Cauchy Integral Formula vs. Residue Theorem

| Property | CIF / GCIF | Residue Theorem |
|---|---|---|
| Simple poles | Yes | Yes |
| Higher-order poles | Yes | Yes |
| Essential singularities | Not directly | Yes |
| Multiple singularities | Isolate each singularity | Sum all residues |

The residue theorem is generally more versatile.

## Real Integrals Using Contour Integration

### Type 1: Trigonometric Integrals

Integrals of the form

$$
\int_0^{2\pi}f(\sin\theta,\cos\theta)\,d\theta
$$

can be converted into contour integrals around
the unit circle.

Let

$$
\boxed{z=e^{i\theta}}
$$

Using Euler's formula:

$$
\boxed{\cos\theta=\frac{z+z^{-1}}2}
$$

$$
\boxed{\sin\theta=\frac{z-z^{-1}}{2i}}
$$

Differentiate $z=e^{i\theta}$:

$$
dz=ie^{i\theta}\,d\theta=iz\,d\theta
$$

$$
\boxed{d\theta=\frac{dz}{iz}}
$$

The interval $0\leq\theta\leq2\pi$ becomes
the CCW contour $\lvert z\rvert=1$.

### Solving Procedure

1. Substitute the expressions for sine and cosine.
2. Replace $d\theta$ with $dz/(iz)$.
3. Simplify into a rational function of $z$.
4. Find all poles.
5. Include only poles satisfying $\lvert z_k\rvert<1$.
6. Apply the residue theorem.

### Example

Evaluate

$$
I=\int_0^{2\pi}\frac1{2-\cos\theta}\,d\theta
$$

Substitute:

$$
I=\oint_C
\frac1{2-\frac12(z+z^{-1})}
\frac{dz}{iz}
$$

Simplify:

$$
I=2i\oint_C\frac1{z^2-4z+1}\,dz
$$

Find poles:

$$
z^2-4z+1=0
$$

$$
z=2\pm\sqrt3
$$

Only $z=2-\sqrt3$ lies inside the unit circle.

Let

$$
g(z)=\frac1{z^2-4z+1}
$$

Using the quotient shortcut:

$$
\operatorname{Res}_{z=2-\sqrt3}g(z)
=\frac1{2z-4}\bigg|_{z=2-\sqrt3}
$$

$$
=-\frac1{2\sqrt3}
$$

Apply the residue theorem:

$$
I=2i(2\pi i)
\left(-\frac1{2\sqrt3}\right)
$$

$$
\boxed{I=\frac{2\pi}{\sqrt3}}
$$

## Type 2: Improper Real Integrals

Integrals of the form

$$
\int_{-\infty}^{\infty}f(x)\,dx
$$

can be evaluated using an upper semicircular contour.

The closed contour consists of:

- Real-axis segment from $-R$ to $R$.
- Upper semicircular arc $C_R$ from $R$ to $-R$.

Therefore,

$$
\oint_C f(z)\,dz
=\int_{-R}^{R}f(x)\,dx
+\int_{C_R}f(z)\,dz
$$

### Conditions

- $f(z)$ is analytic in the upper half-plane
  except at finitely many isolated poles.
- No poles on the real axis.
- The semicircular arc integral approaches zero.

A sufficient decay condition is

$$
\lvert f(z)\rvert\leq\frac{M}{R^2}
$$

for sufficiently large $R$ on $C_R$.

Taking $R\to\infty$:

$$
\boxed{
\int_{-\infty}^{\infty}f(x)\,dx
=2\pi i\sum_{\operatorname{Im}(z_k)>0}
\operatorname{Res}_{z=z_k}f(z)
}
$$

Only poles in the upper half-plane contribute.

## Why the Semicircular Integral Vanishes

Parameterize the upper semicircle:

$$
z=Re^{i\theta},\qquad0\leq\theta\leq\pi
$$

$$
dz=iRe^{i\theta}\,d\theta
$$

Using the integral inequality (ML estimate):

$$
\left\lvert\int_{C_R}f(z)\,dz\right\rvert
\leq\int_0^\pi
\lvert f(Re^{i\theta})\rvert R\,d\theta
$$

Using the decay condition:

$$
\leq\int_0^\pi\frac{M}{R^2}R\,d\theta
=\frac{\pi M}{R}
$$

Since

$$
\lim_{R\to\infty}\frac{\pi M}{R}=0
$$

we obtain

$$
\boxed{
\lim_{R\to\infty}\int_{C_R}f(z)\,dz=0
}
$$

## Example: Improper Real Integral

Evaluate

$$
I=\int_{-\infty}^{\infty}
\frac1{x^2+2x+2}\,dx
$$

Define

$$
f(z)=\frac1{z^2+2z+2}
$$

Find poles:

$$
z^2+2z+2=0
\implies z=-1\pm i
$$

Only $z=-1+i$ lies in the upper half-plane.

The integrand decays as $1/R^2$, so the
semicircular integral vanishes.

Calculate the residue:

$$
\operatorname{Res}_{z=-1+i}f(z)
=\frac1{2z+2}\bigg|_{z=-1+i}
=\frac1{2i}
$$

Therefore,

$$
I=2\pi i\left(\frac1{2i}\right)
$$

$$
\boxed{I=\pi}
$$

## Real Integral Shortcuts

### Rational Functions

For a rational function

$$
f(z)=\frac{P(z)}{Q(z)}
$$

the sufficient decay condition is satisfied if

$$
\deg Q-\deg P\geq2
$$

assuming there are no real-axis poles.

### Even Functions

If $f(-x)=f(x)$, then

$$
\boxed{
\int_0^\infty f(x)\,dx
=\frac12\int_{-\infty}^{\infty}f(x)\,dx
}
$$

## Integration Method Summary

| Integral type | Contour / method |
|---|---|
| Complex closed contour | Residue theorem |
| Trigonometric integral over $0$ to $2\pi$ | Unit circle, $z=e^{i\theta}$ |
| Improper real rational integral | Upper semicircle |
| Essential singularity | Laurent series |
| Higher-order pole | Derivative formula or Laurent series |

> [!important] Exam Tips
> - Always identify which poles lie inside the contour.
> - For essential singularities, extract the $1/z$ term
>   when expanding about the origin.
> - For trigonometric integrals, remember $d\theta=dz/(iz)$.
> - Unit circle: include poles with modulus less than 1.
> - Upper semicircle: include poles with positive imaginary part.
> - Verify that the semicircular integral vanishes.
> - Do not forget constant factors outside contour integrals.
> - Zero total residue means zero contour integral.
> - For even functions, remember the factor of $1/2$.