---
title: Singularities and Residue Theorem
---

## Laurent Series Regions Review

Given

$$
f(z)=\frac{1}{z(z-2)(z-3i)}
$$

Singularities occur at $z=0,2,3i$.

Possible Laurent series regions depend on the expansion center.

| Center | Distances to singularities | Regions |
|---|---|---|
| $0$ | $0,2,3$ | $0<\lvert z\rvert<2$, $2<\lvert z\rvert<3$, $\lvert z\rvert>3$ |
| $2$ | $0,2,\sqrt{13}$ | $0<\lvert z-2\rvert<2$, $2<\lvert z-2\rvert<\sqrt{13}$, $\lvert z-2\rvert>\sqrt{13}$ |
| $3i$ | $0,3,\sqrt{13}$ | $0<\lvert z-3i\rvert<3$, $3<\lvert z-3i\rvert<\sqrt{13}$, $\lvert z-3i\rvert>\sqrt{13}$ |

A Laurent series cannot have a singularity within
its annulus of convergence.

See [[Taylor and Laurent Series]].

## Isolated Singularities

A point $z_0$ is an isolated singularity if:

- $f(z)$ is not analytic at $z_0$.
- $f(z)$ is analytic in a punctured neighbourhood:

$$
0<\lvert z-z_0\rvert<\varepsilon
$$

Example:

$$
f(z)=\frac1{z(z^2+1)}
$$

Isolated singularities: $z=0,\pm i$.

A non-isolated singularity occurs when other singularities
accumulate near it.

Example:

$$
f(z)=\frac1{\sin(1/z)}
$$

Singularities at $z=1/(n\pi)$ accumulate at $z=0$,
so the origin is not an isolated singularity.

## Classification of Singularities

Recall the Laurent series:

$$
f(z)=\sum_{n=0}^{\infty}a_n(z-z_0)^n
+\sum_{n=1}^{\infty}\frac{b_n}{(z-z_0)^n}
$$

The negative-power terms form the principal part:

$$
P(z)=\sum_{n=1}^{\infty}\frac{b_n}{(z-z_0)^n}
$$

| Principal part | Classification |
|---|---|
| No negative-power terms | Removable singularity |
| Only $(z-z_0)^{-1}$ | Simple pole |
| Finite negative powers, highest order $m$ | Pole of order $m$ |
| Infinitely many negative powers | Essential singularity |

### Example 1: Pole of Order 2

$$
\frac{e^z}{z^2}
=\frac1{z^2}+\frac1z+\frac12+\frac{z}{3!}+\cdots
$$

Principal part:

$$
P(z)=\frac1{z^2}+\frac1z
$$

Therefore, $z=0$ is a pole of order $2$.

### Example 2: Essential Singularity

$$
e^{1/z}=1+\frac1z+\frac1{2!z^2}
+\frac1{3!z^3}+\cdots
$$

There are infinitely many negative powers.

Therefore, $z=0$ is an essential singularity.

## Determining Pole Order

If

$$
f(z)=\frac{p(z)}{q(z)}
$$

and the numerator has a zero of order $k$ while
the denominator has a zero of order $m$ at $z_0$,
then after cancellation:

$$
\boxed{\text{Pole order}=m-k}
$$

provided $m>k$.

### Exercise: Classify at $z=0$

| Function | Leading Laurent term | Classification |
|---|---|---|
| $\frac{1-\cos(z^2)}{z^5}$ | $\frac1{2z}$ | Simple pole |
| $\frac{1-\sin z}{z^4}$ | $\frac1{z^4}$ | Order 4 |
| $\frac{e^{3z^2}-1}{z^3}$ | $\frac3z$ | Simple pole |
| $z^7\cos(1/z)$ | Infinitely many negative powers | Essential |

> [!warning]
> Do not determine pole order from the denominator alone.
> The numerator may cancel some negative powers.

## Residue

The residue of $f(z)$ at an isolated singularity $z_0$
is the coefficient of $(z-z_0)^{-1}$ in the local
Laurent series.

$$
\boxed{
\operatorname{Res}_{z=z_0}f(z)=b_1
}
$$

For a small CCW contour enclosing only $z_0$:

$$
\boxed{
\oint_C f(z)\,dz
=2\pi i\operatorname{Res}_{z=z_0}f(z)
}
$$

Only the coefficient of $(z-z_0)^{-1}$ contributes
to the contour integral.

## Method 1: Laurent Series

Expand the function around $z_0$ and extract the
coefficient of $(z-z_0)^{-1}$.

Example:

$$
\frac{e^z}{z^2}
=\frac1{z^2}+\frac1z+\frac12+\cdots
$$

Therefore,

$$
\boxed{
\operatorname{Res}_{z=0}\frac{e^z}{z^2}=1
}
$$

This method works for poles and essential singularities.

## Method 2: Simple Pole Limit

If $z_0$ is a simple pole:

$$
\boxed{
\operatorname{Res}_{z=z_0}f(z)
=\lim_{z\to z_0}(z-z_0)f(z)
}
$$

### Example

$$
f(z)=\frac1{z(z-1)}
$$

At $z=0$:

$$
\operatorname{Res}_{z=0}f(z)
=\lim_{z\to0}\frac1{z-1}
=\boxed{-1}
$$

At $z=1$:

$$
\operatorname{Res}_{z=1}f(z)
=\lim_{z\to1}\frac1z
=\boxed{1}
$$

## Method 3: Quotient Shortcut for Simple Poles

Given

$$
f(z)=\frac{p(z)}{q(z)}
$$

where $p,q$ are analytic near $z_0$ and

$$
q(z_0)=0,\qquad q'(z_0)\neq0,\qquad p(z_0)\neq0
$$

then

$$
\boxed{
\operatorname{Res}_{z=z_0}f(z)
=\frac{p(z_0)}{q'(z_0)}
}
$$

### Example 1

$$
f(z)=\frac1{1-z^3},\qquad z_0=1
$$

$$
p(z)=1,\qquad q'(z)=-3z^2
$$

$$
\boxed{
\operatorname{Res}_{z=1}f(z)=-\frac13
}
$$

### Example 2

$$
f(z)=\frac{z+1}{z^2+9}
$$

Simple poles:

$$
z=\pm3i
$$

Since $q'(z)=2z$:

$$
\operatorname{Res}_{z=3i}f(z)
=\frac{3i+1}{6i}
=\boxed{\frac12-\frac i6}
$$

$$
\operatorname{Res}_{z=-3i}f(z)
=\frac{-3i+1}{-6i}
=\boxed{\frac12+\frac i6}
$$

## Method 4: Pole of Order m

If $z_0$ is a pole of order $m$:

$$
\boxed{
\operatorname{Res}_{z=z_0}f(z)
=
\frac1{(m-1)!}
\lim_{z\to z_0}
\frac{d^{m-1}}{dz^{m-1}}
\left[(z-z_0)^m f(z)\right]
}
$$

| Pole order | Derivative order | Factor |
|---|---|---|
| $m=1$ | 0 | $1$ |
| $m=2$ | 1 | $1$ |
| $m=3$ | 2 | $1/2!$ |
| $m=4$ | 3 | $1/3!$ |

### Example

$$
f(z)=\frac{z^3+2z}{(z-i)^3}
$$

Pole of order $3$ at $z=i$.

$$
\begin{aligned}
\operatorname{Res}_{z=i}f(z)
&=\frac1{2!}\lim_{z\to i}
\frac{d^2}{dz^2}(z^3+2z)\\
&=\frac12(6i)\\
&=\boxed{3i}
\end{aligned}
$$

## Residue Using Known Series

Sometimes Laurent expansion is easier than
taking higher-order derivatives.

### Example

Find the residue at $z=0$:

$$
f(z)=\frac{\sinh z}{z^4(1-z^2)}
$$

Recall:

$$
\sinh z=z+\frac{z^3}{3!}+\frac{z^5}{5!}+\cdots
$$

$$
\frac1{1-z^2}=1+z^2+z^4+\cdots
$$

Substitute:

$$
f(z)=\frac1{z^4}
(1+z^2+z^4+\cdots)
\left(z+\frac{z^3}{3!}+\cdots\right)
$$

Only terms contributing to $z^{-1}$ are needed.

$$
f(z)=\frac1{z^3}
+\left(1+\frac1{3!}\right)\frac1z+\cdots
$$

Therefore,

$$
\boxed{
\operatorname{Res}_{z=0}f(z)=\frac76
}
$$

The actual pole order is $3$, since $\sinh z$
has a first-order zero at the origin.

## Residue Theorem

Let $C$ be a positively oriented simple closed contour.

If $f(z)$ is analytic on and inside $C$ except
at finitely many isolated singularities
$z_1,z_2,\ldots,z_n$ inside $C$, then

$$
\boxed{
\oint_C f(z)\,dz
=
2\pi i\sum_{k=1}^{n}
\operatorname{Res}_{z=z_k}f(z)
}
$$

### Conditions

- The contour is closed.
- Positive orientation means CCW.
- Singularities must be isolated.
- No singularities on the contour.
- Include only singularities inside the contour.

### Proof Idea

Using deformation of paths, replace the original
contour with small contours around each singularity.

$$
\oint_C f(z)\,dz
=\sum_{k=1}^{n}\oint_{C_k}f(z)\,dz
$$

Each small contour contributes:

$$
\oint_{C_k}f(z)\,dz
=2\pi i\operatorname{Res}_{z=z_k}f(z)
$$

Adding these gives the Residue Theorem.

## Choosing a Residue Method

| Situation | Best method |
|---|---|
| Simple pole with factored denominator | Limit formula |
| Simple pole of $p(z)/q(z)$ | $p(z_0)/q'(z_0)$ |
| Higher-order pole | Derivative formula |
| Complicated higher derivatives | Laurent series |
| Essential singularity | Laurent series |
| Multiple enclosed singularities | Residue Theorem |

## Contour Integration Decision Guide

| Situation | Method |
|---|---|
| Analytic on and inside closed contour | Cauchy-Goursat |
| One enclosed singularity in CIF form | Cauchy Integral Formula |
| Higher-power denominator in GCIF form | Generalized CIF |
| Multiple isolated singularities | Residue Theorem |
| Nonanalytic function such as $\bar z$ | Direct parameterization |

## Exam Solving Procedure

1. Factor the denominator.
2. Identify all singularities.
3. Determine which singularities lie inside $C$.
4. Determine the actual order of each pole.
5. Choose the easiest residue calculation method.
6. Sum the residues inside $C$.
7. Multiply by $2\pi i$ for CCW orientation
   or $-2\pi i$ for CW orientation.

> [!important] Key Formulas
> Simple pole:
>
> $$
> \operatorname{Res}_{z=z_0}f(z)
> =\lim_{z\to z_0}(z-z_0)f(z)
> $$
>
> Quotient shortcut:
>
> $$
> \operatorname{Res}_{z=z_0}f(z)
> =\frac{p(z_0)}{q'(z_0)}
> $$
>
> Pole of order $m$:
>
> $$
> \operatorname{Res}_{z=z_0}f(z)
> =\frac1{(m-1)!}
> \lim_{z\to z_0}
> \frac{d^{m-1}}{dz^{m-1}}
> [(z-z_0)^mf(z)]
> $$
>
> Residue Theorem:
>
> $$
> \oint_C f(z)\,dz
> =2\pi i\sum\operatorname{Res}f(z)
> $$