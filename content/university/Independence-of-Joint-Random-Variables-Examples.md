---
title: Independence of Joint Random Variables - Examples
---

## Testing Independence

$X$ and $Y$ are independent if

$$
\boxed{f_{XY}(x,y)=f_X(x)f_Y(y)}
$$

### Method 1: Marginalization

1. Find the marginal PDFs:

$$
f_X(x)=\int_{-\infty}^{\infty}f_{XY}(x,y)\,dy
$$

$$
f_Y(y)=\int_{-\infty}^{\infty}f_{XY}(x,y)\,dx
$$

2. Check whether their product equals the joint PDF.

### Method 2: Factorization

If the entire joint PDF can be separated into

$$
\boxed{f_{XY}(x,y)=h(x)g(y)}
$$

where $h(x)$ depends only on $x$ and $g(y)$ depends
only on $y$, then $X$ and $Y$ are independent.

The individual factors do not need to be normalized PDFs.

> [!important]
> Check both the expression and the support.
> The support must be a Cartesian product of the
> individual supports (up to sets of probability zero).

## Example 25.1: Independent Random Variables

Given:

$$
f_{XY}(x,y)=
\begin{cases}
6e^{-2x-3y}, & x>0,\ y>0\\
0, & \text{otherwise}
\end{cases}
$$

Marginal PDFs:

$$
f_X(x)=\int_0^\infty 6e^{-2x-3y}\,dy
=2e^{-2x},\quad x>0
$$

$$
f_Y(y)=\int_0^\infty 6e^{-2x-3y}\,dx
=3e^{-3y},\quad y>0
$$

Both marginals are zero outside their respective supports.

Since

$$
f_X(x)f_Y(y)=6e^{-2x-3y}=f_{XY}(x,y)
$$

on the joint support, and both sides are zero elsewhere,

$$
\boxed{X\text{ and }Y\text{ are independent}}
$$

## Example 25.2: Dependent Random Variables

Given:

$$
f_{XY}(x,y)=
\begin{cases}
24xy, & x>0,\ y>0,\ x+y<1\\
0, & \text{otherwise}
\end{cases}
$$

Although $24xy$ can be factored, the support is triangular:

$$
0<x<1,\qquad 0<y<1-x
$$

Knowing $X$ restricts the possible values of $Y$.

Therefore,

$$
\boxed{X\text{ and }Y\text{ are not independent}}
$$

## Example 25.3: Meeting Problem

Two people arrive independently and uniformly
between noon and 1 pm.

$$
X,Y\sim U(0,60)
$$

By independence:

$$
f_{XY}(x,y)=\frac{1}{3600},
\quad 0\leq x,y\leq60
$$

The waiting time is

$$
W=\max(X,Y)-\min(X,Y)=|X-Y|
$$

Find the probability of waiting longer than 10 minutes:

$$
P(W>10)=P(|X-Y|>10)
$$

$$
=P(Y>X+10)+P(X>Y+10)
$$

By symmetry:

$$
=2P(Y>X+10)
$$

$$
=\frac{2}{3600}
\int_0^{50}\int_{x+10}^{60}dy\,dx
$$

$$
=\frac{1}{1800}\int_0^{50}(50-x)\,dx
$$

$$
\boxed{P(W>10)=\frac{25}{36}}
$$

### Area Method (Shortcut)

The desired region consists of two triangles.

$$
P(W>10)
=\frac{2(\frac12\times50^2)}{60^2}
=\frac{25}{36}
$$

## Exam Tips

- Independence: joint PDF = product of marginal PDFs.
- Factorization is faster than marginalization.
- Always check the support before concluding independence.
- Triangular or circular support with positive density
  throughout its interior implies dependence.
- Rectangular support alone does not guarantee independence.
- Waiting time between two arrivals: $|X-Y|$.
- Uniform joint PDF: use area ratios to avoid integration.
- First arrival: $\min(X,Y)$.
- Last arrival: $\max(X,Y)$.
