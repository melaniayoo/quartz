---
title: Jointly Distributed Random Variables Examples
---

## Joint Probability

For jointly continuous random variables:

$$
P((X,Y)\in A)=\iint_A f_{XY}(x,y)\,dx\,dy
$$

Always determine the support and sketch the region
before setting integration bounds.

## Example 23.1: Joint Exponential PDF

Given:

$$
f_{XY}(x,y)=
\begin{cases}
2e^{-x-2y}, & x>0,\ y>0\\
0, & \text{otherwise}
\end{cases}
$$

### a) Rectangular Region

$$
P(X>1,Y<1)
=\int_0^1\int_1^\infty 2e^{-x-2y}\,dx\,dy
$$

$$
\boxed{P(X>1,Y<1)=e^{-1}-e^{-3}}
$$

### b) Non-Rectangular Region

For $X<Y$, the integration bounds are:

- $0<y<\infty$
- $0<x<y$

$$
P(X<Y)
=\int_0^\infty\int_0^y 2e^{-x-2y}\,dx\,dy
$$

$$
\boxed{P(X<Y)=\frac13}
$$

### c) Marginal Probability

For $a>0$, integrate over all possible values of $Y$:

$$
P(X<a)=\int_0^\infty\int_0^a
2e^{-x-2y}\,dx\,dy
$$

$$
\boxed{P(X<a)=1-e^{-a}}
$$

## Example 23.2: Uniform Distribution on a Disk

Given:

$$
f_{XY}(x,y)=
\begin{cases}
c, & x^2+y^2\leq R^2\\
0, & \text{otherwise}
\end{cases}
$$

### a) Normalization

Since the area of the disk is $\pi R^2$:

$$
1=c\pi R^2
$$

$$
\boxed{c=\frac{1}{\pi R^2}}
$$

> [!tip]
> For a uniform joint distribution,
> probability = desired area / total area.

### b) Marginal PDF of X

From the support:

$$
x^2+y^2\leq R^2
$$

$$
-\sqrt{R^2-x^2}\leq y\leq\sqrt{R^2-x^2}
$$

Integrate out $Y$:

$$
f_X(x)=\int_{-\sqrt{R^2-x^2}}^{\sqrt{R^2-x^2}}
\frac{1}{\pi R^2}\,dy
$$

$$
\boxed{
f_X(x)=
\begin{cases}
\frac{2\sqrt{R^2-x^2}}{\pi R^2}, & |x|\leq R\\
0, & \text{otherwise}
\end{cases}
}
$$

### c) Distribution of Distance

Let $D=\sqrt{X^2+Y^2}$.

For $0\leq a\leq R$:

$$
F_D(a)=P(D\leq a)
=P(X^2+Y^2\leq a^2)
$$

Using the area ratio:

$$
F_D(a)=\frac{\pi a^2}{\pi R^2}
=\frac{a^2}{R^2}
$$

Therefore,

$$
F_D(a)=
\begin{cases}
0, & a<0\\
\frac{a^2}{R^2}, & 0\leq a\leq R\\
1, & a>R
\end{cases}
$$

Differentiating:

$$
\boxed{
f_D(a)=
\begin{cases}
\frac{2a}{R^2}, & 0<a<R\\
0, & \text{otherwise}
\end{cases}
}
$$

### d) Expected Distance

$$
E[D]=\int_0^R af_D(a)\,da
=\int_0^R\frac{2a^2}{R^2}\,da
$$

$$
\boxed{E[D]=\frac{2R}{3}}
$$

## Example 23.3: Ratio of Random Variables

Given $f_{XY}(x,y)=e^{-(x+y)}$ for $x,y>0$,
and zero otherwise.

Find the PDF of $Z=X/Y$.

Since $Z>0$, for $a>0$:

$$
F_Z(a)=P\left(\frac{X}{Y}\leq a\right)
=P(X\leq aY)
$$

$$
=\int_0^\infty\int_0^{ay}e^{-(x+y)}\,dx\,dy
$$

$$
=1-\frac{1}{1+a}
$$

Differentiating:

$$
\boxed{
f_Z(a)=
\begin{cases}
\frac{1}{(1+a)^2}, & a>0\\
0, & \text{otherwise}
\end{cases}
}
$$

## Exam Tips

- Unknown constant $c$: normalize the joint PDF to 1.
- Rectangular region: constant integration bounds.
- Non-rectangular region: variable integration bounds.
- Marginal PDF: integrate out the unwanted variable.
- Uniform joint PDF: use area ratios when possible.
- For $Z=g(X,Y)$, find the CDF first:

$$
F_Z(z)=P(g(X,Y)\leq z)
$$

Then differentiate:

$$
f_Z(z)=\frac{d}{dz}F_Z(z)
$$

- Always determine the support of the transformed variable.

## Related Notes

- [[Jointly Distributed Random Variables]]
- [[Distribution of a Function of a Random Variable]]
- [[Exponential Random Variable]]