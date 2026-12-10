---
title: Real Integrals and Inverse Fourier Transforms
---

## Improper Real Integrals

Recall that if the semicircular arc integral vanishes,

$$
\boxed{
\int_{-\infty}^{\infty}f(x)\,dx
=2\pi i\sum_{\operatorname{Im}(z_k)>0}
\operatorname{Res}_{z=z_k}f(z)
}
$$

Conditions:

- No poles on the real axis.
- Finitely many poles in the upper half-plane.
- Sufficient decay: $f(z)=O(1/R^2)$ as $R\to\infty$.

See [[Applications of the Residue Theorem]].

### Example

Evaluate

$$
I=\int_{-\infty}^{\infty}\frac{1}{1+x^6}\,dx
$$

Find the poles:

$$
z^6=-1=e^{i(\pi+2n\pi)}
$$

$$
z_n=e^{i(\pi/6+n\pi/3)},
\qquad n=0,1,\ldots,5
$$

Only three poles lie in the upper half-plane:

$$
z_0=e^{i\pi/6},\quad
z_1=e^{i\pi/2},\quad
z_2=e^{i5\pi/6}
$$

Using the simple pole quotient formula:

$$
\operatorname{Res}_{z=z_k}f(z)
=\frac{1}{6z_k^5}
$$

Since $z_k^6=-1$, we can simplify:

$$
\frac{1}{6z_k^5}=-\frac{z_k}{6}
$$

The residues are

$$
\begin{aligned}
\operatorname{Res}_{z=z_0}f(z)
&=\frac{-\sqrt3-i}{12}\\
\operatorname{Res}_{z=z_1}f(z)
&=-\frac{i}{6}\\
\operatorname{Res}_{z=z_2}f(z)
&=\frac{\sqrt3-i}{12}
\end{aligned}
$$

Therefore,

$$
I=2\pi i\left(-\frac{i}{3}\right)
$$

$$
\boxed{I=\frac{2\pi}{3}}
$$

## Integrals Involving Sine and Cosine

Consider integrals of the form

$$
\int_{-\infty}^{\infty}f(x)e^{ikx}\,dx
$$

Using Euler's formula:

$$
e^{ikx}=\cos(kx)+i\sin(kx)
$$

For real-valued $f(x)$:

$$
\boxed{
\int_{-\infty}^{\infty}f(x)\cos(kx)\,dx
=\operatorname{Re}
\left(\int_{-\infty}^{\infty}f(x)e^{ikx}\,dx\right)
}
$$

$$
\boxed{
\int_{-\infty}^{\infty}f(x)\sin(kx)\,dx
=\operatorname{Im}
\left(\int_{-\infty}^{\infty}f(x)e^{ikx}\,dx\right)
}
$$

If the resulting real integrand is even:

$$
\int_0^\infty g(x)\,dx
=\frac12\int_{-\infty}^{\infty}g(x)\,dx
$$

## Jordan's Lemma

Jordan's lemma allows us to neglect the semicircular
arc integral when an exponential factor is present.

For

$$
\int_{C_R}f(z)e^{ikz}\,dz
$$

if $f(z)\to0$ uniformly along the arc as $R\to\infty$,
then the appropriate arc integral vanishes.

### Choosing the Contour

| Condition | Half-plane | Orientation |
|---|---|---|
| $k>0$ | Upper | CCW |
| $k<0$ | Lower | CW |

Why?

Let $z=x+iy$:

$$
e^{ikz}=e^{ikx-ky}
$$

Therefore,

$$
\lvert e^{ikz}\rvert=e^{-ky}
$$

Choose the half-plane where the exponential decays.

### Residue Formulas

For $k>0$:

$$
\boxed{
\int_{-\infty}^{\infty}f(x)e^{ikx}\,dx
=2\pi i\sum_{\operatorname{Im}(z_k)>0}
\operatorname{Res}[f(z)e^{ikz}]
}
$$

For $k<0$:

$$
\boxed{
\int_{-\infty}^{\infty}f(x)e^{ikx}\,dx
=-2\pi i\sum_{\operatorname{Im}(z_k)<0}
\operatorname{Res}[f(z)e^{ikz}]
}
$$

Assume there are no real-axis poles and Jordan's
lemma applies.

> [!important]
> The lower semicircular contour is clockwise,
> so the residue formula requires a negative sign.

## Decay Conditions Comparison

| Integral type | Sufficient decay |
|---|---|
| $\int_{-\infty}^{\infty}f(x)\,dx$ | $O(1/R^2)$ |
| $\int_{-\infty}^{\infty}f(x)e^{ikx}\,dx$, $k\neq0$ | $O(1/R)$ |

The exponential factor allows a weaker decay condition.

## Example: Cosine Integral

Evaluate

$$
I=\int_0^\infty\frac{\cos(ax)}{x^2+1}\,dx
$$

Assume $a>0$.

Since the integrand is even:

$$
I=\frac12\operatorname{Re}
\left(
\int_{-\infty}^{\infty}
\frac{e^{iax}}{x^2+1}\,dx
\right)
$$

Consider

$$
f(z)=\frac{e^{iaz}}{z^2+1}
$$

Poles:

$$
z=\pm i
$$

Since $a>0$, close the contour in the upper half-plane.

Only $z=i$ contributes:

$$
\operatorname{Res}_{z=i}f(z)
=\frac{e^{iai}}{2i}
=\frac{e^{-a}}{2i}
$$

Thus,

$$
\int_{-\infty}^{\infty}
\frac{e^{iax}}{x^2+1}\,dx
=\pi e^{-a}
$$

Taking the real part and dividing by two:

$$
\boxed{I=\frac{\pi}{2}e^{-a}}
$$

For any real $a$, the general result is

$$
\boxed{
I=\frac{\pi}{2}e^{-\lvert a\rvert}
}
$$

## Fourier and Inverse Fourier Transforms

### Fourier Transform

$$
\boxed{
F(\omega)=\int_{-\infty}^{\infty}
f(x)e^{-i\omega x}\,dx
}
$$

### Inverse Fourier Transform

$$
\boxed{
f(x)=\frac1{2\pi}
\int_{-\infty}^{\infty}
F(\omega)e^{i\omega x}\,d\omega
}
$$

Treat $\omega$ as a complex variable and evaluate
using the residue theorem and Jordan's lemma.

## Inverse Fourier Transform Using Residues

The sign of $x$ determines which contour to use.

### Case 1: $x>0$

Close in the upper half-plane (CCW).

$$
f(x)=\frac1{2\pi}(2\pi i)
\sum_{\operatorname{Im}(\omega_k)>0}
\operatorname{Res}[F(\omega)e^{i\omega x}]
$$

Therefore,

$$
\boxed{
f(x)=i\sum_{\operatorname{Im}(\omega_k)>0}
\operatorname{Res}[F(\omega)e^{i\omega x}]
}
$$

### Case 2: $x<0$

Close in the lower half-plane (CW).

$$
\boxed{
f(x)=-i\sum_{\operatorname{Im}(\omega_k)<0}
\operatorname{Res}[F(\omega)e^{i\omega x}]
}
$$

### Quick Reference

| Condition | Enclosed poles | Multiplier |
|---|---|---|
| $x>0$ | $\operatorname{Im}(\omega)>0$ | $+i$ |
| $x<0$ | $\operatorname{Im}(\omega)<0$ | $-i$ |
| $x=0$ | Evaluate separately if needed | — |

These multipliers include the inverse Fourier
transform factor $1/(2\pi)$.

## Heaviside Step Function

$$
H(x)=
\begin{cases}
1,&x>0\\
0,&x<0
\end{cases}
$$

Similarly,

$$
H(-x)=
\begin{cases}
0,&x>0\\
1,&x<0
\end{cases}
$$

Used to express piecewise inverse Fourier transforms.

## Example 1: One Pole

Find the inverse Fourier transform of

$$
F(\omega)=\frac1{a+i\omega},
\qquad a>0
$$

Find the pole:

$$
a+i\omega=0
\implies\omega=ia
$$

The pole is in the upper half-plane.

### For $x>0$

$$
\operatorname{Res}_{\omega=ia}
\frac{e^{i\omega x}}{a+i\omega}
=\frac{e^{-ax}}{i}
$$

Therefore,

$$
f(x)=i\frac{e^{-ax}}i=e^{-ax}
$$

### For $x<0$

There are no poles in the lower half-plane.

$$
f(x)=0
$$

Final result:

$$
\boxed{
f(x)=
\begin{cases}
e^{-ax},&x>0\\
0,&x<0
\end{cases}
}
$$

Using the Heaviside function:

$$
\boxed{f(x)=e^{-ax}H(x)}
$$

## Example 2: Poles in Both Half-Planes

Find the inverse Fourier transform of

$$
F(\omega)=\frac1{\omega^2+i\omega+2}
$$

Factor:

$$
F(\omega)=\frac1{(\omega-i)(\omega+2i)}
$$

Poles:

- $\omega=i$: upper half-plane.
- $\omega=-2i$: lower half-plane.

### For $x>0$

$$
\operatorname{Res}_{\omega=i}
[F(\omega)e^{i\omega x}]
=\frac{e^{-x}}{3i}
$$

$$
f(x)=i\frac{e^{-x}}{3i}
=\frac13e^{-x}
$$

### For $x<0$

$$
\operatorname{Res}_{\omega=-2i}
[F(\omega)e^{i\omega x}]
=\frac{e^{2x}}{-3i}
$$

$$
f(x)=-i\frac{e^{2x}}{-3i}
=\frac13e^{2x}
$$

### Final Result

$$
\boxed{
f(x)=\frac13
\begin{cases}
e^{-x},&x>0\\
e^{2x},&x<0
\end{cases}
}
$$

Using Heaviside functions:

$$
\boxed{
f(x)=\frac13
[e^{-x}H(x)+e^{2x}H(-x)]
}
$$

Alternatively,

$$
f(x)=\frac13
[e^{2x}+(e^{-x}-e^{2x})H(x)]
$$

## Integration Method Summary

| Integral type | Method |
|---|---|
| $\int_0^{2\pi}f(\sin\theta,\cos\theta)\,d\theta$ | Unit circle, $z=e^{i\theta}$ |
| $\int_{-\infty}^{\infty}f(x)\,dx$ | Upper semicircle |
| $\int_{-\infty}^{\infty}f(x)\cos(kx)\,dx$ | Real part of exponential integral |
| $\int_{-\infty}^{\infty}f(x)\sin(kx)\,dx$ | Imaginary part of exponential integral |
| Inverse Fourier transform, $x>0$ | Upper semicircle, $+i\sum\operatorname{Res}$ |
| Inverse Fourier transform, $x<0$ | Lower semicircle, $-i\sum\operatorname{Res}$ |

> [!important] Exam Tips
> - Always find all poles before choosing the contour.
> - Include the exponential factor when calculating residues.
> - Cosine corresponds to the real part.
> - Sine corresponds to the imaginary part.
> - Divide by two only if the real integrand is even
>   and converting from the whole real line to $[0,\infty)$.
> - Jordan's lemma: positive exponent coefficient
>   means upper half-plane.
> - Negative exponent coefficient means lower half-plane.
> - Lower half-plane contour introduces a negative sign.
> - For inverse Fourier transforms, remember that
>   $2\pi$ cancels, leaving $+i$ or $-i$.
> - If there are no enclosed poles, the result is zero
>   when the arc integral vanishes.