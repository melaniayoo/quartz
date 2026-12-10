---
title: Taylor and Laurent Series
---

## Contour Integration Review

### Cauchy-Goursat Theorem

If $f(z)$ is analytic on and inside a closed contour $C$:

$$
\boxed{\oint_C f(z)\,dz=0}
$$

- Singularities outside the contour do not contribute.
- Singularities inside the contour require further analysis.
- For entire functions, integrals along paths with the same
  starting and ending points are equal.

See [[Cauchy-Goursat Theorem and Deformation of Paths]]
and [[Cauchy Integral Formula]].

## Taylor Series

If $f(z)$ is analytic around $z_0$, then

$$
\boxed{
f(z)=\sum_{n=0}^{\infty}
\frac{f^{(n)}(z_0)}{n!}(z-z_0)^n
}
$$

Region of convergence:

$$
\lvert z-z_0\rvert<R
$$

where $R$ is the distance from the expansion center
$z_0$ to the nearest singularity.

A Taylor series centered at $z_0=0$ is called a
**Maclaurin series**.

## Common Taylor Series

### Exponential

$$
e^z=\sum_{n=0}^{\infty}\frac{z^n}{n!}
$$

$$
=1+z+\frac{z^2}{2!}+\frac{z^3}{3!}+\cdots
$$

Converges for all $z\in\mathbb C$.

### Sine

$$
\sin z=\sum_{n=0}^{\infty}
\frac{(-1)^nz^{2n+1}}{(2n+1)!}
$$

$$
=z-\frac{z^3}{3!}+\frac{z^5}{5!}-\cdots
$$

Converges for all $z\in\mathbb C$.

### Cosine

$$
\cos z=\sum_{n=0}^{\infty}
\frac{(-1)^nz^{2n}}{(2n)!}
$$

$$
=1-\frac{z^2}{2!}+\frac{z^4}{4!}-\cdots
$$

Converges for all $z\in\mathbb C$.

### Geometric Series

$$
\boxed{
\frac1{1-z}=\sum_{n=0}^{\infty}z^n
}
$$

$$
=1+z+z^2+z^3+\cdots
$$

Valid for $\lvert z\rvert<1$.

Substituting $-z$:

$$
\boxed{
\frac1{1+z}=\sum_{n=0}^{\infty}(-1)^nz^n
}
$$

Valid for $\lvert z\rvert<1$.

> [!important]
> Most Taylor and Laurent series problems can be solved
> by rewriting the function into geometric series form.

## Taylor Series About a Different Center

### Example: Expand $1/z$ About $z_0=1$

Rewrite the function in terms of $(z-1)$:

$$
\frac1z=\frac1{1+(z-1)}
$$

Using the geometric series:

$$
\boxed{
\frac1z=\sum_{n=0}^{\infty}(-1)^n(z-1)^n
}
$$

$$
=1-(z-1)+(z-1)^2-\cdots
$$

Region of convergence:

$$
\boxed{\lvert z-1\rvert<1}
$$

The nearest singularity is $z=0$, which is distance
$1$ from the expansion center $z_0=1$.

## Laurent Series

Unlike Taylor series, Laurent series allow negative
powers of $(z-z_0)$.

If $f(z)$ is analytic throughout the annulus

$$
R_1<\lvert z-z_0\rvert<R_2
$$

then

$$
\boxed{
f(z)=
\sum_{n=0}^{\infty}a_n(z-z_0)^n
+
\sum_{n=1}^{\infty}\frac{b_n}{(z-z_0)^n}
}
$$

Equivalently,

$$
f(z)=\sum_{n=-\infty}^{\infty}c_n(z-z_0)^n
$$

- $R_1$ may be zero.
- $R_2$ may be infinity.
- Different annular regions may have different expansions.

### Laurent Coefficients

$$
a_n=\frac1{2\pi i}
\oint_C\frac{f(z)}{(z-z_0)^{n+1}}\,dz
$$

$$
b_n=\frac1{2\pi i}
\oint_C f(z)(z-z_0)^{n-1}\,dz
$$

Here, $C$ is a CCW contour within the annulus
that encloses the expansion center.

## Principal Part

The principal part consists of all negative-power terms:

$$
\boxed{
P(z)=\frac{b_1}{z-z_0}
+\frac{b_2}{(z-z_0)^2}
+\frac{b_3}{(z-z_0)^3}+\cdots
}
$$

### Example

Given

$$
f(z)=\frac{e^z}{z^2}
$$

Expand the exponential:

$$
\frac{e^z}{z^2}
=\frac1{z^2}
\left(1+z+\frac{z^2}{2!}
+\frac{z^3}{3!}+\cdots\right)
$$

Therefore,

$$
\boxed{
f(z)=\frac1{z^2}+\frac1z
+\frac12+\frac{z}{3!}
+\frac{z^2}{4!}+\cdots
}
$$

Region of convergence:

$$
0<\lvert z\rvert<\infty
$$

Principal part:

$$
\boxed{P(z)=\frac1{z^2}+\frac1z}
$$

This is a Laurent series, not a Taylor series,
because it contains negative powers.

## Important Coefficient: $b_1$

Setting $n=1$ in the Laurent coefficient formula:

$$
b_1=\frac1{2\pi i}\oint_C f(z)\,dz
$$

Therefore,

$$
\boxed{\oint_C f(z)\,dz=2\pi i b_1}
$$

The coefficient $b_1$ is the coefficient of

$$
\frac1{z-z_0}
$$

and is called the **residue** at $z_0$ when the
expansion is valid in a punctured neighbourhood of $z_0$.

For the previous example:

$$
\frac{e^z}{z^2}
=\frac1{z^2}+\frac1z+\cdots
$$

Since $b_1=1$:

$$
\boxed{\oint_C\frac{e^z}{z^2}\,dz=2\pi i}
$$

assuming $C$ encloses the origin once CCW.

## Finding Laurent Series in Different Regions

### Example: Expand About $z_0=0$

$$
f(z)=\frac1{z(z-1)}
$$

Singularities:

$$
z=0,\qquad z=1
$$

There are two regions of expansion.

### Region 1: $0<\lvert z\rvert<1$

Rewrite using positive powers of $z$:

$$
f(z)=-\frac1z\frac1{1-z}
$$

Apply the geometric series:

$$
f(z)=-\frac1z\sum_{n=0}^{\infty}z^n
$$

Therefore,

$$
\boxed{
f(z)=-\sum_{n=0}^{\infty}z^{n-1}
}
$$

$$
=-\frac1z-1-z-z^2-\cdots
$$

### Region 2: $\lvert z\rvert>1$

Rewrite using negative powers of $z$:

$$
f(z)=\frac1{z^2}\frac1{1-1/z}
$$

Since $\lvert 1/z\rvert<1$:

$$
f(z)=\frac1{z^2}
\sum_{n=0}^{\infty}\left(\frac1z\right)^n
$$

Therefore,

$$
\boxed{
f(z)=\sum_{n=0}^{\infty}\frac1{z^{n+2}}
}
$$

$$
=\frac1{z^2}+\frac1{z^3}
+\frac1{z^4}+\cdots
$$

## Geometric Series Rewrite Strategy

Let $w=z-z_0$.

### Interior Region

For $\lvert w\rvert<\lvert a\rvert$:

$$
\frac1{w-a}
=-\frac1a\frac1{1-w/a}
$$

$$
\boxed{
\frac1{w-a}
=-\sum_{n=0}^{\infty}\frac{w^n}{a^{n+1}}
}
$$

### Exterior Region

For $\lvert w\rvert>\lvert a\rvert$:

$$
\frac1{w-a}
=\frac1w\frac1{1-a/w}
$$

$$
\boxed{
\frac1{w-a}
=\sum_{n=0}^{\infty}\frac{a^n}{w^{n+1}}
}
$$

| Region | Geometric series variable |
|---|---|
| Interior | $w/a$ |
| Exterior | $a/w$ |

Always choose the geometric series variable so that
its modulus is less than $1$.

## Determining the Number of Laurent Series

1. Identify all singularities.
2. Identify the expansion center $z_0$.
3. Calculate the distance from each singularity to $z_0$.
4. Sort the distinct positive distances.
5. Use these distances to divide the plane into annuli.

> [!important]
> The number of possible expansions depends on the
> number of distinct singularity distances, not simply
> the number of singularities.

### Example 1

$$
f(z)=\frac{z^2}
{(z+1)(z-3i)(z-(1+i))}
$$

Expansion center:

$$
z_0=-1
$$

| Singularity | Distance from $z_0$ |
|---|---|
| $-1$ | $0$ |
| $1+i$ | $\sqrt5$ |
| $3i$ | $\sqrt{10}$ |

There are three Laurent series:

$$
\boxed{0<\lvert z+1\rvert<\sqrt5}
$$

$$
\boxed{\sqrt5<\lvert z+1\rvert<\sqrt{10}}
$$

$$
\boxed{\lvert z+1\rvert>\sqrt{10}}
$$

### Example 2

$$
f(z)=\frac1{(z^2-1)(z^2-9)}
$$

Expansion center:

$$
z_0=1
$$

| Singularity | Distance from $z_0$ |
|---|---|
| $1$ | $0$ |
| $-1$ | $2$ |
| $3$ | $2$ |
| $-3$ | $4$ |

Although there are four singularities, two have
the same distance from the expansion center.

Therefore, there are three Laurent series:

$$
\boxed{0<\lvert z-1\rvert<2}
$$

$$
\boxed{2<\lvert z-1\rvert<4}
$$

$$
\boxed{\lvert z-1\rvert>4}
$$

## Taylor vs. Laurent Series

| Property | Taylor | Laurent |
|---|---|---|
| Positive powers | Yes | Yes |
| Constant term | Yes | Yes |
| Negative powers | No | Allowed |
| Region | Disk | Annulus |
| Singular at expansion center | No | Allowed |
| Principal part | None | Negative-power terms |

A Taylor series is a special case of a Laurent series
with no negative-power terms.

## Exam Solving Procedure

1. Factor the denominator.
2. Identify singularities.
3. Determine the expansion center.
4. Determine the required region of convergence.
5. Rewrite using known Taylor or geometric series.
6. Expand and simplify the powers.
7. State the region of convergence.

> [!important] Exam Tips
> - Taylor series: nonnegative powers only.
> - Laurent series: negative powers are allowed.
> - Radius of convergence = distance to nearest singularity.
> - Laurent regions depend on distinct singularity distances.
> - Interior expansions generally use positive powers.
> - Exterior expansions generally use negative powers.
> - Principal part = all negative-power terms.
> - Residue = coefficient of $(z-z_0)^{-1}$ in the
>   local Laurent expansion.
> - For a CCW contour in the annulus enclosing the center,
>   the contour integral equals $2\pi i b_1$.