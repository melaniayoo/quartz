---
title: Cauchy Integral Formula
---

## Cauchy Integral Formula (CIF)

If $f(z)$ is analytic on and inside a simple closed
CCW contour $C$, and $z_0$ lies inside $C$, then

$$
\boxed{
f(z_0)=\frac{1}{2\pi i}
\oint_C\frac{f(z)}{z-z_0}\,dz
}
$$

For evaluating contour integrals, rearrange:

$$
\boxed{
\oint_C\frac{f(z)}{z-z_0}\,dz
=2\pi i f(z_0)
}
$$

### Conditions

- $f(z)$ must be analytic on and inside $C$.
- $z_0$ must lie inside $C$.
- $C$ must have CCW orientation.
- The integrand may have a singularity at $z_0$.

> [!important]
> The numerator $f(z)$ must be analytic, not necessarily
> the entire integrand.

## Proof Using Deformation of Paths

Deform $C$ into a small circle $C_1$ centered at $z_0$:

$$
z=z_0+ae^{i\theta}
$$

$$
dz=iae^{i\theta}\,d\theta
$$

By [[Cauchy-Goursat Theorem and Deformation of Paths]]:

$$
\begin{aligned}
\oint_C\frac{f(z)}{z-z_0}\,dz
&=\oint_{C_1}\frac{f(z)}{z-z_0}\,dz\\
&=i\int_0^{2\pi}f(z_0+ae^{i\theta})\,d\theta
\end{aligned}
$$

As $a\to0$:

$$
=i f(z_0)\int_0^{2\pi}d\theta
=2\pi i f(z_0)
$$

## Identifying Singularities

For a circular contour

$$
C:\lvert z-c\rvert=R
$$

| Condition | Location of singularity $z_0$ |
|---|---|
| $\lvert z_0-c\rvert<R$ | Inside |
| $\lvert z_0-c\rvert>R$ | Outside |
| $\lvert z_0-c\rvert=R$ | On contour |

### Choosing the Method

| Singularities | Method |
|---|---|
| None inside or on $C$ | Cauchy-Goursat |
| One simple singularity inside | CIF |
| One higher-order pole inside | Generalized CIF |
| Multiple isolated poles inside | Partial fractions or path deformation |
| Pole on contour | Ordinary integral undefined |

## Example 1: Basic CIF

$$
\oint_C\frac{\cos z}{z-1}\,dz,
\qquad C:\lvert z\rvert=2
$$

Identify:

$$
f(z)=\cos z,\qquad z_0=1
$$

Since $z_0=1$ is inside $C$:

$$
\boxed{
\oint_C\frac{\cos z}{z-1}\,dz
=2\pi i\cos1
}
$$

## Example 2: Rewrite the Denominator

$$
\oint_C\frac{z}{2z-i}\,dz
$$

Rewrite into CIF form:

$$
\frac{z}{2z-i}
=\frac{z/2}{z-i/2}
$$

Therefore,

$$
f(z)=\frac z2,\qquad z_0=\frac i2
$$

| Contour | Result |
|---|---|
| $\lvert z-1\rvert=1$ | $0$ |
| $\lvert z\rvert=1$ | $-\pi/2$ |
| Square with vertices $\pm1\pm i$ | $-\pi/2$ |

For contours enclosing $i/2$:

$$
2\pi i f(i/2)
=2\pi i\left(\frac i4\right)
=\boxed{-\frac\pi2}
$$

## Example 3: Singularities Outside the Contour

$$
\oint_C\frac{z}{(9-z^2)(z+i)}\,dz,
\qquad C:\lvert z\rvert=2
$$

Singularities:

$$
z=\pm3,\quad z=-i
$$

Only $z=-i$ lies inside $C$.

Choose

$$
f(z)=\frac{z}{9-z^2},\qquad z_0=-i
$$

Although $f(z)$ has singularities at $\pm3$,
it is analytic on and inside $C$.

Apply CIF:

$$
2\pi i f(-i)
=2\pi i\frac{-i}{9-(-i)^2}
$$

$$
\boxed{\frac\pi5}
$$

## Multiple Singularities

When multiple isolated singularities lie inside $C$,
use either:

1. Partial fraction decomposition.
2. Deformation into smaller contours around each singularity.

### Example

$$
\oint_C\frac{2z-2}{(z+1)(z-3)}\,dz
$$

Singularities:

$$
z=-1,\qquad z=3
$$

Partial fraction decomposition:

$$
\frac{2z-2}{(z+1)(z-3)}
=\frac1{z+1}+\frac1{z-3}
$$

For $C_1:\lvert z\rvert=4$, both singularities are inside:

$$
\boxed{
\oint_{C_1}f(z)\,dz
=2\pi i+2\pi i=4\pi i
}
$$

For $C_2:\lvert z\rvert=2$, only $z=-1$ is inside:

$$
\boxed{\oint_{C_2}f(z)\,dz=2\pi i}
$$

### Deformation of Paths

If $C$ encloses multiple isolated singularities,
deform it into smaller CCW contours surrounding
each singularity:

$$
\boxed{
\oint_C f(z)\,dz
=\sum_{k=1}^{m}\oint_{C_k}f(z)\,dz
}
$$

The connecting paths cancel because their orientations
are opposite.

## Generalized Cauchy Integral Formula (GCIF)

For an analytic function $f(z)$:

$$
\boxed{
f^{(n)}(z_0)
=\frac{n!}{2\pi i}
\oint_C\frac{f(z)}{(z-z_0)^{n+1}}\,dz
}
$$

Rearrange for evaluating integrals:

$$
\boxed{
\oint_C\frac{f(z)}{(z-z_0)^{n+1}}\,dz
=\frac{2\pi i}{n!}f^{(n)}(z_0)
}
$$

### Determining the Derivative Order

| Denominator | $n$ | Result |
|---|---|---|
| $(z-z_0)$ | 0 | $2\pi i f(z_0)$ |
| $(z-z_0)^2$ | 1 | $2\pi i f'(z_0)$ |
| $(z-z_0)^3$ | 2 | $\pi i f''(z_0)$ |
| $(z-z_0)^4$ | 3 | $\pi i f'''(z_0)/3$ |
| $(z-z_0)^m$ | $m-1$ | $2\pi i f^{(m-1)}(z_0)/(m-1)!$ |

> [!important]
> Derivative order = denominator power minus one.
>
> Remember to divide by the factorial.

### Implication of GCIF

If $f$ is analytic, derivatives of all orders exist
and are also analytic.

## Example 4: Generalized CIF

$$
\oint_C\frac{e^{2z}}{z^4}\,dz,
\qquad C:\lvert z\rvert=1
$$

Identify:

$$
f(z)=e^{2z},\qquad z_0=0,\qquad n=3
$$

Differentiate three times:

$$
f'''(z)=8e^{2z}
$$

$$
f'''(0)=8
$$

Apply GCIF:

$$
\oint_C\frac{e^{2z}}{z^4}\,dz
=\frac{2\pi i}{3!}(8)
$$

$$
\boxed{\frac{8\pi i}{3}}
$$

## Example 5: Combining CIF, GCIF and Path Deformation

Evaluate

$$
I=\oint_C\frac{z+2}{(z^2+1)z^3}\,dz
$$

where

$$
C:\lvert z-(1+i)\rvert=2
$$

Factor the denominator:

$$
z^2+1=(z-i)(z+i)
$$

Singularities:

| Singularity | Distance from $1+i$ | Location |
|---|---|---|
| $0$ | $\sqrt2$ | Inside |
| $i$ | $1$ | Inside |
| $-i$ | $\sqrt5$ | Outside |

Deform the contour into $C_1$ around $0$
and $C_2$ around $i$.

$$
I=I_1+I_2
$$

### At $z_0=0$: GCIF

$$
I_1=\oint_{C_1}\frac{f_1(z)}{z^3}\,dz
$$

where

$$
f_1(z)=\frac{z+2}{z^2+1}
$$

Since $n=2$:

$$
I_1=\frac{2\pi i}{2!}f_1''(0)
$$

Using $f_1''(0)=-4$:

$$
I_1=-4\pi i
$$

### At $z_0=i$: CIF

$$
I_2=\oint_{C_2}\frac{f_2(z)}{z-i}\,dz
$$

where

$$
f_2(z)=\frac{z+2}{z^3(z+i)}
$$

$$
f_2(i)=\frac{2+i}{2}
$$

Therefore,

$$
I_2=2\pi i\left(\frac{2+i}{2}\right)
=-\pi+2\pi i
$$

### Final Result

$$
I=-4\pi i-\pi+2\pi i
$$

$$
\boxed{I=-\pi-2\pi i}
$$

## Exam Solving Procedure

1. Factor the denominator.
2. Identify all singularities.
3. Determine which singularities are inside $C$.
4. Rewrite the integrand into CIF or GCIF form.
5. Check that the remaining function $f(z)$ is analytic
   on and inside the relevant contour.
6. Determine the required derivative order.
7. Evaluate at $z_0$.
8. Add contributions from all enclosed singularities.
9. Check the orientation.

## Formula Summary

| Method | Formula |
|---|---|
| Cauchy-Goursat | $\oint_C f(z)\,dz=0$ |
| CIF | $\oint_C\frac{f(z)}{z-z_0}\,dz=2\pi i f(z_0)$ |
| GCIF | $\oint_C\frac{f(z)}{(z-z_0)^{n+1}}\,dz=\frac{2\pi i}{n!}f^{(n)}(z_0)$ |

> [!important] Exam Tips
> - Only enclosed singularities contribute.
> - Singularity outside $C$: no contribution.
> - Always rewrite the denominator as $(z-z_0)^m$.
> - For GCIF, $n=m-1$.
> - Do not forget the factorial.
> - CCW is positive; CW reverses the sign.
> - A singularity inside does not automatically imply
>   a nonzero integral.
> - For multiple singularities, isolate each one
>   before applying CIF or GCIF.