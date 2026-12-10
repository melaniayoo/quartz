---
title: Multiple Joint Random Variables and Independence
---

## Multiple Joint Random Variables

The joint distribution can be extended to $n$ random
variables $X_1,X_2,\ldots,X_n$.

### Joint CDF

$$
F_{X_1,\ldots,X_n}(a_1,\ldots,a_n)
=P(X_1\leq a_1,\ldots,X_n\leq a_n)
$$

### Joint PMF (Discrete)

$$
p_{X_1,\ldots,X_n}(x_1,\ldots,x_n)
=P(X_1=x_1,\ldots,X_n=x_n)
$$

Normalization:

$$
\sum_{x_1,\ldots,x_n}
p_{X_1,\ldots,X_n}(x_1,\ldots,x_n)=1
$$

Marginalization (eliminate $X_1$):

$$
p_{X_2,\ldots,X_n}(x_2,\ldots,x_n)
=\sum_{x_1}p_{X_1,\ldots,X_n}(x_1,\ldots,x_n)
$$

### Joint PDF (Continuous)

For a region $C\subseteq\mathbb{R}^n$:

$$
P((X_1,\ldots,X_n)\in C)
=\int_C\cdots\int f_{X_1,\ldots,X_n}
\,dx_1\cdots dx_n
$$

Normalization:

$$
\int_{-\infty}^{\infty}\cdots
\int_{-\infty}^{\infty}
f_{X_1,\ldots,X_n}\,dx_1\cdots dx_n=1
$$

Marginalization (eliminate $X_1$):

$$
f_{X_2,\ldots,X_n}(x_2,\ldots,x_n)
=\int_{-\infty}^{\infty}
f_{X_1,\ldots,X_n}(x_1,\ldots,x_n)\,dx_1
$$

> [!tip]
> Marginalization means eliminating unwanted variables.
> Discrete: sum. Continuous: integrate.

## Example 24.1: Uniform Distribution on a Solid Sphere

Given:

$$
f_{XYZ}(x,y,z)=
\begin{cases}
c, & x^2+y^2+z^2\leq R^2\\
0, & \text{otherwise}
\end{cases}
$$

### Normalization

Using the volume of a sphere:

$$
1=c\frac{4}{3}\pi R^3
$$

$$
\boxed{c=\frac{3}{4\pi R^3}}
$$

### Marginal PDF of X and Y

Eliminate $Z$ by integration.

From the support:

$$
-\sqrt{R^2-x^2-y^2}
\leq z\leq
\sqrt{R^2-x^2-y^2}
$$

Let $a=\sqrt{R^2-x^2-y^2}$.

$$
f_{XY}(x,y)=\int_{-a}^{a}c\,dz=2ac
$$

Therefore,

$$
\boxed{
f_{XY}(x,y)=
\begin{cases}
\frac{3\sqrt{R^2-x^2-y^2}}{2\pi R^3},
& x^2+y^2\leq R^2\\
0, & \text{otherwise}
\end{cases}
}
$$

## Independent Random Variables

Two random variables are independent if knowing
one does not change the distribution of the other.

### General Definition

For all sets $A,B\subseteq\mathbb{R}$:

$$
\boxed{
P(X\in A,Y\in B)
=P(X\in A)P(Y\in B)
}
$$

### Equivalent Independence Conditions

**CDF (both discrete and continuous):**

$$
\boxed{F_{XY}(x,y)=F_X(x)F_Y(y)}
$$

**PMF (discrete):**

$$
\boxed{p_{XY}(x,y)=p_X(x)p_Y(y)}
$$

**PDF (continuous):**

$$
\boxed{f_{XY}(x,y)=f_X(x)f_Y(y)}
$$

The PMF/CDF equality must hold for all $x,y$,
and the PDF equality must hold almost everywhere.

## Testing Independence

1. Find the marginal distributions.
2. Multiply the marginal distributions.
3. Compare the product with the joint distribution.

$$
f_{XY}(x,y)=f_X(x)f_Y(y)
\Rightarrow \text{Independent}
$$

$$
f_{XY}(x,y)\neq f_X(x)f_Y(y)
\text{ on a region of positive area}
\Rightarrow \text{Dependent}
$$

> [!important]
> Check the entire support, not just the formula
> inside the support.

## Independence of Multiple Random Variables

$X_1,\ldots,X_n$ are mutually independent if

$$
P(X_1\in A_1,\ldots,X_n\in A_n)
=\prod_{i=1}^{n}P(X_i\in A_i)
$$

Equivalently,

$$
F_{X_1,\ldots,X_n}(x_1,\ldots,x_n)
=\prod_{i=1}^{n}F_{X_i}(x_i)
$$

An infinite collection of random variables is
independent if every finite subset is independent.

## Exam Tips

- Unknown constant $c$: normalize to 1.
- Uniform 2D distribution: $c=1/\text{Area}$.
- Uniform 3D distribution: $c=1/\text{Volume}$.
- Find $f_{XY}(x,y)$ from $f_{XYZ}(x,y,z)$:
  integrate with respect to $z$.
- Independence: joint distribution = product of marginals.
- A single discrete counterexample disproves independence.
- Pairwise independence does not necessarily imply
  mutual independence.
